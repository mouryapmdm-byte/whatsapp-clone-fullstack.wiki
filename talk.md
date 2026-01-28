whatsapp-clone/
├── backend/
│   ├── index.js           # Main server (all-in-one)
│   ├── package.json
│   └── .env
└── mobile/
    ├── App.js            # Main React Native app
    ├── package.json
    └── services/         # API & Socket services
const express = require('express');
const http = require('http');
const socketIo = require('socket.io');
const mongoose = require('mongoose');
const cors = require('cors');
const bcrypt = require('bcrypt');
const jwt = require('jsonwebtoken');
require('dotenv').config();

const app = express();
const server = http.createServer(app);
const io = socketIo(server, { cors: { origin: '*' } });

// Middleware
app.use(cors());
app.use(express.json());

// Connect to MongoDB (use MongoDB Atlas for cloud)
mongoose.connect(process.env.MONGODB_URI || 'mongodb://localhost:27017/whatsapp', {
  useNewUrlParser: true,
  useUnifiedTopology: true
});

// ==================== DATABASE MODELS ====================
const UserSchema = new mongoose.Schema({
  phone: { type: String, unique: true, required: true },
  name: { type: String, required: true },
  profilePic: { type: String, default: '' },
  online: { type: Boolean, default: false },
  lastSeen: { type: Date, default: Date.now }
});

const ChatSchema = new mongoose.Schema({
  participants: [{ type: mongoose.Schema.Types.ObjectId, ref: 'User' }],
  isGroup: { type: Boolean, default: false },
  groupName: String,
  groupAdmin: mongoose.Schema.Types.ObjectId,
  lastMessage: { type: mongoose.Schema.Types.ObjectId, ref: 'Message' }
}, { timestamps: true });

const MessageSchema = new mongoose.Schema({
  chat: { type: mongoose.Schema.Types.ObjectId, ref: 'Chat', required: true },
  sender: { type: mongoose.Schema.Types.ObjectId, ref: 'User', required: true },
  text: { type: String, required: true },
  type: { type: String, default: 'text' }, // text, image, video
  readBy: [{ userId: mongoose.Schema.Types.ObjectId, readAt: Date }]
}, { timestamps: true });

const User = mongoose.model('User', UserSchema);
const Chat = mongoose.model('Chat', ChatSchema);
const Message = mongoose.model('Message', MessageSchema);

// ==================== AUTHENTICATION ====================
// Simple phone-based auth (for demo)
app.post('/api/register', async (req, res) => {
  try {
    const { phone, name } = req.body;
    const hashedPhone = await bcrypt.hash(phone, 10);
    
    let user = await User.findOne({ phone });
    if (user) return res.status(400).json({ error: 'User exists' });
    
    user = new User({ phone: hashedPhone, name });
    await user.save();
    
    const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET || 'secret');
    res.json({ token, user: { id: user._id, name, phone } });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.post('/api/login', async (req, res) => {
  try {
    const { phone } = req.body;
    const user = await User.findOne({ phone });
    if (!user) return res.status(404).json({ error: 'User not found' });
    
    const token = jwt.sign({ userId: user._id }, process.env.JWT_SECRET || 'secret');
    user.online = true;
    await user.save();
    
    res.json({ token, user: { id: user._id, name: user.name, phone } });
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ==================== CHAT ENDPOINTS ====================
app.post('/api/chats', async (req, res) => {
  try {
    const { participantIds, isGroup, groupName } = req.body;
    const chat = new Chat({
      participants: participantIds,
      isGroup,
      groupName: isGroup ? groupName : null
    });
    await chat.save();
    res.json(chat);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/chats/:userId', async (req, res) => {
  try {
    const chats = await Chat.find({ participants: req.params.userId })
      .populate('participants', 'name phone online')
      .populate('lastMessage')
      .sort({ updatedAt: -1 });
    res.json(chats);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

app.get('/api/messages/:chatId', async (req, res) => {
  try {
    const messages = await Message.find({ chat: req.params.chatId })
      .populate('sender', 'name phone')
      .sort({ createdAt: 1 });
    res.json(messages);
  } catch (error) {
    res.status(500).json({ error: error.message });
  }
});

// ==================== SOCKET.IO REAL-TIME ====================
const onlineUsers = new Map();

io.use(async (socket, next) => {
  try {
    const token = socket.handshake.auth.token;
    if (!token) throw new Error('No token');
    
    const decoded = jwt.verify(token, process.env.JWT_SECRET || 'secret');
    const user = await User.findById(decoded.userId);
    if (!user) throw new Error('User not found');
    
    socket.userId = user._id;
    next();
  } catch (error) {
    next(new Error('Authentication error'));
  }
});

io.on('connection', (socket) => {
  console.log('User connected:', socket.userId);
  onlineUsers.set(socket.userId.toString(), socket.id);
  
  // Update user status
  User.findByIdAndUpdate(socket.userId, { online: true, lastSeen: new Date() });
  
  // Join user's personal room
  socket.join(`user_${socket.userId}`);
  
  // ===== MESSAGING =====
  socket.on('join_chat', (chatId) => {
    socket.join(`chat_${chatId}`);
    console.log(`User ${socket.userId} joined chat ${chatId}`);
  });
  
  socket.on('send_message', async (data) => {
    try {
      const { chatId, text, type } = data;
      
      // Save message to DB
      const message = new Message({
        chat: chatId,
        sender: socket.userId,
        text,
        type
      });
      await message.save();
      
      // Update chat's last message
      await Chat.findByIdAndUpdate(chatId, { lastMessage: message._id });
      
      // Populate sender info
      await message.populate('sender', 'name phone');
      
      // Emit to all in chat room
      io.to(`chat_${chatId}`).emit('receive_message', message);
      
      // Send delivery notification to sender
      socket.emit('message_sent', { status: 'delivered', messageId: message._id });
      
    } catch (error) {
      console.error('Send message error:', error);
      socket.emit('error', { message: 'Failed to send message' });
    }
  });
  
  socket.on('typing', (data) => {
    const { chatId, isTyping } = data;
    socket.to(`chat_${chatId}`).emit('typing', {
      userId: socket.userId,
      isTyping
    });
  });
  
  socket.on('mark_read', async (data) => {
    const { messageId } = data;
    await Message.findByIdAndUpdate(messageId, {
      $push: { readBy: { userId: socket.userId, readAt: new Date() } }
    });
  });
  
  // ===== CALLS =====
  socket.on('call_user', (data) => {
    const { recipientId, offer } = data;
    io.to(`user_${recipientId}`).emit('incoming_call', {
      callerId: socket.userId,
      offer
    });
  });
  
  socket.on('call_answer', (data) => {
    const { callerId, answer } = data;
    io.to(`user_${callerId}`).emit('call_answered', { answer });
  });
  
  socket.on('ice_candidate', (data) => {
    const { recipientId, candidate } = data;
    io.to(`user_${recipientId}`).emit('ice_candidate', { candidate });
  });
  // ===== DISCONNECT =====
  socket.on('disconnect', () => {
    console.log('User disconnected:', socket.userId);
    onlineUsers.delete(socket.userId.toString());
    User.findByIdAndUpdate(socket.userId, { online: false, lastSeen: new Date() });
    
    // Notify contacts
    // (You'd need to implement contact notification logic here)
  });
});

// Start server
const PORT = process.env.PORT || 5000;
server.listen(PORT, () => {
  console.log(`🚀 Backend running on port ${PORT}`);
  console.log(`📡 Socket.IO ready for connections`);
});
{
  "name": "whatsapp-backend",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js",
    "dev": "nodemon index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "socket.io": "^4.5.4",
    "mongoose": "^7.0.3",
    "bcrypt": "^5.1.0",
    "jsonwebtoken": "^9.0.0",
    "cors": "^2.8.5",
    "dotenv": "^16.0.3"
  }
}MONGODB_URI=mongodb://localhost:27017/whatsapp
JWT_SECRET=your_super_secret_key_change_this
PORT=5000
import React, { useState, useEffect } from 'react';
import { NavigationContainer } from '@react-navigation/native';
import { createBottomTabNavigator } from '@react-navigation/bottom-tabs';
import { createStackNavigator } from '@react-navigation/stack';
import { 
  View, Text, TextInput, TouchableOpacity, FlatList, 
  StyleSheet, SafeAreaView, KeyboardAvoidingView, Platform 
} from 'react-native';
import Ionicons from 'react-native-vector-icons/Ionicons';
import AsyncStorage from '@react-native-async-storage/async-storage';
import { io } from 'socket.io-client';

// ==================== SOCKET SERVICE ====================
const socket = io('http://YOUR_COMPUTER_IP:5000', {
  transports: ['websocket']
});

// ==================== API SERVICE ====================
const API_BASE = 'http://YOUR_COMPUTER_IP:5000/api';

const apiService = {
  login: async (phone) => {
    const response = await fetch(`${API_BASE}/login`, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ phone })
    });
    return response.json();
  },
  
  getChats: async (userId) => {
    const response = await fetch(`${API_BASE}/chats/${userId}`);
    return response.json();
  },
  
  getMessages: async (chatId) => {
    const response = await fetch(`${API_BASE}/messages/${chatId}`);
    return response.json();
  }
};

// ==================== LOGIN SCREEN ====================
function LoginScreen({ navigation }) {
  const [phone, setPhone] = useState('');
  
  const handleLogin = async () => {
    if (!phone) return;
    
    try {
      const result = await apiService.login(phone);
      if (result.token) {
        await AsyncStorage.setItem('userToken', result.token);
        await AsyncStorage.setItem('userData', JSON.stringify(result.user));
        
        // Connect socket with token
        socket.auth = { token: result.token };
        socket.connect();
        
        navigation.replace('MainApp');
      }
    } catch (error) {
      console.error('Login error:', error);
    }
  };
  
  return (
    <View style={loginStyles.container}>
      <Text style={loginStyles.title}>WhatsApp Clone</Text>
      <TextInput
        style={loginStyles.input}
        placeholder="Enter phone number"
        value={phone}
        onChangeText={setPhone}
        keyboardType="phone-pad"
      />
      <TouchableOpacity style={loginStyles.button} onPress={handleLogin}>
        <Text style={loginStyles.buttonText}>Login</Text>
      </TouchableOpacity>
    </View>
  );
}

// ==================== CHATS SCREEN ====================
function ChatsScreen({ navigation }) {
  const [chats, setChats] = useState([]);
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    loadUserAndChats();
    
    // Listen for new messages
    socket.on('receive_message', handleNewMessage);
    
    return () => {
      socket.off('receive_message', handleNewMessage);
    };
  }, []);
  
  const loadUserAndChats = async () => {
    try {
      const userData = await AsyncStorage.getItem('userData');
      if (userData) {
        const parsedUser = JSON.parse(userData);
        setUser(parsedUser);
        
        // Load chats
        const chatsData = await apiService.getChats(parsedUser.id);
        setChats(chatsData);
      }
    } catch (error) {
      console.error('Load error:', error);
    }
  };
  
  const handleNewMessage = (message) => {
    // Update chat list
    setChats(prevChats => {
      return prevChats.map(chat => {
        if (chat._id === message.chat) {
          return { ...chat, lastMessage: message, updatedAt: new Date() };
        }
        return chat;
      }).sort((a, b) => new Date(b.updatedAt) - new Date(a.updatedAt));
    });
  };
  
  const renderChatItem = ({ item }) => (
    <TouchableOpacity
      style={styles.chatItem}
      onPress={() => navigation.navigate('ChatDetail', { 
        chatId: item._id,
        chatName: item.isGroup ? item.groupName : 
          item.participants?.find(p => p._id !== user?.id)?.name || 'Chat'
      })}
    >
      <View style={styles.avatar}>
        <Text style={styles.avatarText}>
          {item.isGroup ? 'G' : 
           item.participants?.find(p => p._id !== user?.id)?.name?.charAt(0) || 'U'}
        </Text>
      </View>
      <View style={styles.chatInfo}>
        <Text style={styles.chatName}>
          {item.isGroup ? item.groupName : 
           item.participants?.find(p => p._id !== user?.id)?.name || 'User'}
        </Text>
        <Text style={styles.lastMessage} numberOfLines={1}>
          {item.lastMessage?.text || 'No messages yet'}
        </Text>
      </View>
      <View style={styles.chatMeta}>
        <Text style={styles.time}>
          {item.lastMessage ? 
            new Date(item.lastMessage.createdAt).toLocaleTimeString([], { hour: '2-digit', minute: '2-digit' }) : 
            ''}
        </Text>
      </View>
    </TouchableOpacity>
  );
  
  return (
    <SafeAreaView style={styles.container}>
      <View style={styles.header}>
        <Text style={styles.headerTitle}>Chats</Text>
        <TouchableOpacity>
          <Ionicons name="search" size={24} color="black" />
        </TouchableOpacity>
      </View>
      
      <FlatList
        data={chats}
        renderItem={renderChatItem}
        keyExtractor={item => item._id}
        ListEmptyComponent={
          <Text style={styles.emptyText}>No chats yet. Start a conversation!</Text>
        }
      />
    </SafeAreaView>
  );
}

// ==================== CHAT DETAIL SCREEN ====================
function ChatDetailScreen({ route, navigation }) {
  const { chatId, chatName } = route.params;
  const [messages, setMessages] = useState([]);
  const [newMessage, setNewMessage] = useState('');
  const [user, setUser] = useState(null);
  
  useEffect(() => {
    loadUserAndMessages();
    
    // Join chat room
    socket.emit('join_chat', chatId);
    
    // Listen for incoming messages
    socket.on('receive_message', handleIncomingMessage);
    socket.on('typing', handleTyping);
    
    return () => {
      socket.off('receive_message', handleIncomingMessage);
      socket.off('typing', handleTyping);
    };
  }, [chatId]);
  
  const loadUserAndMessages = async () => {
    try {
      const userData = await AsyncStorage.getItem('userData');
      if (userData) setUser(JSON.parse(userData));
      
      const messagesData = await apiService.getMessages(chatId);
      setMessages(messagesData);
    } catch (error) {
      console.error('Load messages error:', error);
    }
  };
  
  const handleIncomingMessage = (message) => {
    if (message.chat === chatId) {
      setMessages(prev => [...prev, message]);
    }
  };
  
  const handleTyping = (data) => {
    // Show typing indicator
    console.log(`${data.userId} is typing: ${data.isTyping}`);
  };
  
  const sendMessage = () => {
    if (!newMessage.trim() || !user) return;
    
    const messageData = {
      chatId,
      text: newMessage,
      type: 'text'
    };
    
    // Send via socket
    socket.emit('send_message', messageData);
    
    // Optimistic update
    const tempMessage = {
      _id: Date.now().toString(),
      chat: chatId,
      sender: { _id: user.id, name: user.name },
      text: newMessage,
      createdAt: new Date(),
      type: 'text'
    };
    
    setMessages(prev => [...prev, tempMessage]);
    setNewMessage('');
  };
  
  const renderMessage = ({ item }) => {
    const isMyMessage = item.sender?._id === user?.id;
    
    return (
      <View style={[
        styles.messageBubble,
        isMyMessage ? styles.myMessage : styles.theirMessage
      ]}>
        <Text style={styles.messageText}>{item.text}</Text>
        <Text style={styles.messageTime}>
          {new Date(item.createdAt).toLocaleTimeString([], { 
            hour: '2-digit', 
            minute: '2-digit' 
          })}
        </Text>
      </View>
    );
  };
  
  return (
    <KeyboardAvoidingView 
      style={styles.chatContainer}
      behavior={Platform.OS === 'ios' ? 'padding' : 'height'}
    >
      <View style={styles.chatHeader}>
        <TouchableOpacity onPress={() => navigation.goBack()}>
          <Ionicons name="arrow-back" size={24} color="white" />
        </TouchableOpacity>
        <Text style={styles.chatHeaderTitle}>{chatName}</Text>
      </View>
      
      <FlatList
        data={messages}
        renderItem={renderMessage}
        keyExtractor={item => item._id}
        style={styles.messagesList}
        contentContainerStyle={{ padding: 10 }}
      />
      
      <View style={styles.inputContainer}>
        <TextInput
          style={styles.textInput}
          value={newMessage}
          onChangeText={setNewMessage}
          placeholder="Type a message..."
          multiline
          onFocus={() => socket.emit('typing', { chatId, isTyping: true })}
          onBlur={() => socket.emit('typing', { chatId, isTyping: false })}
        />
        <TouchableOpacity style={styles.sendButton} onPress={sendMessage}>
          <Ionicons name="send" size={24} color="white" />
        </TouchableOpacity>
      </View>
    </KeyboardAvoidingView>
  );
}

// ==================== OTHER SCREENS ====================
function UpdatesScreen() {
  return (
    <View style={styles.screen}>
      <Text style={styles.screenTitle}>Status Updates</Text>
    </View>
  );
}

function CommunitiesScreen() {
  return (
    <View style={styles.screen}>
      <Text style={styles.screenTitle}>Communities</Text>
    </View>
  );
}

function CallsScreen() {
  return (
    <View style={styles.screen}>
      <Text style={styles.screenTitle}>Calls</Text>
    </View>
  );
}

// ==================== NAVIGATION ====================
const Tab = createBottomTabNavigator();
const Stack = createStackNavigator();

function ChatsStack() {
  return (
    <Stack.Navigator>
      <Stack.Screen 
        name="ChatsList" 
        component={ChatsScreen}
        options={{ headerShown: false }}
      />
      <Stack.Screen 
        name="ChatDetail" 
        component={ChatDetailScreen}
        options={{ headerShown: false }}
      />
    </Stack.Navigator>
  );
}

function MainApp() {
  return (
    <Tab.Navigator
      screenOptions={({ route }) => ({
        tabBarIcon: ({ focused, color, size }) => {
          let iconName;
          if (route.name === 'Chats') iconName = focused ? 'chatbubbles' : 'chatbubbles-outline';
          else if (route.name === 'Updates') iconName = focused ? 'refresh-circle' : 'refresh-circle-outline';
          else if (route.name === 'Communities') iconName = focused ? 'people' : 'people-outline';
          else if (route.name === 'Calls') iconName = focused ? 'call' : 'call-outline';
          return <Ionicons name={iconName} size={size} color={color} />;
        },
        tabBarActiveTintColor: '#25D366',
        tabBarInactiveTintColor: 'gray',
        tabBarStyle: { backgroundColor: 'white' }
      })}
    >
      <Tab.Screen name="Chats" component={ChatsStack} options={{ headerShown: false }} />
      <Tab.Screen name="Updates" component={UpdatesScreen} />
      <Tab.Screen name="Communities" component={CommunitiesScreen} />
      <Tab.Screen name="Calls" component={CallsScreen} />
    </Tab.Navigator>
  );
}

// ==================== MAIN APP ====================
export default function App() {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  
  useEffect(() => {
    checkLoginStatus();
  }, []);
  
  const checkLoginStatus = async () => {
    const token = await AsyncStorage.getItem('userToken');
    setIsLoggedIn(!!token);
  };
  
  return (
    <NavigationContainer>
      {isLoggedIn ? <MainApp /> : <LoginScreen />}
    </NavigationContainer>
  );
}

// ==================== STYLES ====================
const loginStyles = StyleSheet.create({
  container: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    padding: 20,
    backgroundColor: '#128C7E'
  },
  title: {
    fontSize: 32,
    fontWeight: 'bold',
    color: 'white',
    marginBottom: 40
  },
  input: {
    width: '100%',
    height: 50,
    backgroundColor: 'white',
    borderRadius: 10,
    paddingHorizontal: 15,
    fontSize: 16,
    marginBottom: 20
  },
  button: {
    width: '100%',
    height: 50,
    backgroundColor: '#25D366',
    borderRadius: 10,
    justifyContent: 'center',
    alignItems: 'center'
  },
  buttonText: {
    color: 'white',
    fontSize: 18,
    fontWeight: 'bold'
  }
});

const styles = StyleSheet.create({
  // Container styles
  container: {
    flex: 1,
    backgroundColor: 'white'
  },
  screen: {
    flex: 1,
    justifyContent: 'center',
    alignItems: 'center',
    backgroundColor: 'white'
  },
  screenTitle: {
    fontSize: 24,
    fontWeight: 'bold',
    color: '#128C7E'
  },
  
  // Header
  header: {
    flexDirection: 'row',
    justifyContent: 'space-between',
    alignItems: 'center',
    paddingHorizontal: 15,
    paddingVertical: 10,
    backgroundColor: '#128C7E'
  },
  headerTitle: {
    fontSize: 22,
    fontWeight: 'bold',
    color: 'white'
  },
  
  // Chat list items
  chatItem: {
    flexDirection: 'row',
    padding: 15,
    borderBottomWidth: 1,
    borderBottomColor: '#f0f0f0',
    alignItems: 'center'
  },
  avatar: {
    width: 50,
    height: 50,
    borderRadius: 25,
    backgroundColor: '#128C7E',
    justifyContent: 'center',
    alignItems: 'center',
    marginRight: 15
  },
  avatarText: {
    color: 'white',
    fontSize: 20,
    fontWeight: 'bold'
  },
  chatInfo: {
    flex: 1
  },
  chatName: {
    fontSize: 18,
    fontWeight: 'bold',
    marginBottom: 3
  },
  lastMessage: {
    fontSize: 14,
    color: '#666'
  },
  chatMeta: {
    alignItems: 'flex-end'
  },
  time: {
    fontSize: 12,
    color: '#999'
  },
  emptyText: {
    textAlign: 'center',
    marginTop: 50,
    fontSize: 16,
    color: '#666'
  },
  
  // Chat detail
  chatContainer: {
    flex: 1,
    backgroundColor: 'white'
  },
  chatHeader: {
    flexDirection: 'row',
    alignItems: 'center',
    paddingHorizontal: 15,
    paddingVertical: 10,
    backgroundColor: '#128C7E'
  },
  chatHeaderTitle: {
    fontSize: 18,
    fontWeight: 'bold',
    color: 'white',
    marginLeft: 15
  },
  messagesList: {
    flex: 1
  },
  messageBubble: {
    maxWidth: '80%',
    padding: 10,
    borderRadius: 15,
    marginVertical: 5
  },
  myMessage: {
    backgroundColor: '#DCF8C6',
    alignSelf: 'flex-end',
    borderBottomRightRadius: 5
  },
  theirMessage: {
    backgroundColor: '#E5E5EA',
    alignSelf: 'flex-start',
    borderBottomLeftRadius: 5
  },
  messageText: {
    fontSize: 16
  },
  messageTime: {
    fontSize: 10,
    color: '#666',
    marginTop: 5,
    alignSelf: 'flex-end'
  },
  
  // Input
  inputContainer: {
    flexDirection: 'row',
    padding: 10,
    borderTopWidth: 1,
    borderTopColor: '#ddd',
    alignItems: 'center'
  },
  textInput: {
    flex: 1,
    borderWidth: 1,
    borderColor: '#ddd',
    borderRadius: 20,
    paddingHorizontal: 15,
    paddingVertical: 10,
    maxHeight: 100
  },
  sendButton: {
    backgroundColor: '#25D366',
    borderRadius: 20,
    width: 40,
    height: 40,
    justifyContent: 'center',
    alignItems: 'center',
    marginLeft: 10
  }
});
{
  "name": "whatsapp-mobile",
  "version": "0.0.1",
  "private": true,
  "scripts": {
    "android": "react-native run-android",
    "ios": "react-native run-ios",
    "start": "react-native start"
  },
  "dependencies": {
    "react": "18.2.0",
    "react-native": "0.72.0",
    "react-native-screens": "^3.22.1",
    "react-native-vector-icons": "^10.0.0",
    "@react-navigation/native": "^6.1.7",
    "@react-navigation/bottom-tabs": "^6.5.8",
    "@react-navigation/stack": "^6.3.17",
    "socket.io-client": "^4.5.4",
    "@react-native-async-storage/async-storage": "^1.18.2"
  }
}
cd backend
npm install
# Edit .env file with your MongoDB URI
npm start
cd mobile
npm install
# Replace YOUR_COMPUTER_IP with your actual IP in App.js
npx react-native run-android