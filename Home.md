Welcome to the whatsapp-clone-fullstack wiki!
whatsapp-clone/
├── backend/
│   ├── src/
│   │   ├── server.js
│   │   └── ... (other backend files)
│   ├── package.json
│   └── .env.example
├── mobile/
│   ├── App.js
│   ├── src/
│   ├── package.json
│   └── ... (other React Native files)
└── README.md
# Initialize a git repository
git init

# Add all your code
git add .

# Make the first commit
git commit -m "Initial commit: Fullstack WhatsApp clone"

# Connect to your GitHub repo (Copy the commands from the page you see after step 2)
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git

# Push your code to GitHub
git push -u origin main
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
name: Create Integration Tests PR

on:
  workflow_dispatch:

permissions:
  contents: write  # needed to create commit + PR

jobs:
  create-pr:
    name: Create branch + PR with integration tests (safe)
    runs-on: ubuntu-latest

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4
        with:
          persist-credentials: true

      - name: Write integration test files (safe variant)
        run: |
          # Create directories
          mkdir -p backend/tests/integration backend/src .github/workflows

          # 1) Workflow to run integration tests (CI) - removed unnecessary Mongo service and wait step
          cat > .github/workflows/backend-integration-tests.yml <<'EOF'
name: Backend Integration Tests

on:
  push:
  pull_request:

permissions:
  contents: read

jobs:
  integration-tests:
    name: Run backend integration tests
    runs-on: ubuntu-latest

    env:
      NODE_ENV: test
      JWT_SECRET: test-jwt-secret

    steps:
      - name: Checkout repository
        uses: actions/checkout@v4

      - name: Use Node.js 18
        uses: actions/setup-node@v4
        with:
          node-version: "18"

      - name: Cache backend node_modules
        uses: actions/cache@v4
        with:
          path: backend/node_modules
          key: ${{ runner.os }}-backend-${{ hashFiles('backend/package-lock.json') }}
          restore-keys: |
            ${{ runner.os }}-backend-

      - name: Install backend dependencies
        working-directory: backend
        run: npm ci

      - name: Run backend tests
        working-directory: backend
        env:
          CI: true
        run: npm test
EOF

          # 2) backend/jest.config.js (unchanged)
          cat > backend/jest.config.js <<'EOF'
module.exports = {
  testEnvironment: 'node',
  testMatch: ['**/tests/**/*.test.js'],
  verbose: true,
  testTimeout: 20000
};
EOF

          # 3) backend/tests/integration/socket.integration.test.js (unchanged, but add more tests if needed)
          # [Your original content here]

          # 4) backend/src/server.testable.js (unchanged)
          # [Your original content here]

      - name: Install required test dependencies (if not present)
        working-directory: backend
        run: |
          npm install --save-dev jest mongodb-memory-server socket.io-client jsonwebtoken
          git add package.json package-lock.json

      - name: Create branch, commit and open PR
        uses: peter-evans/create-pull-request@v6
        with:
          token: ${{ secrets.GITHUB_TOKEN }}
          commit-message: ci: add backend integration tests + workflow (safe)
          branch: ci/add-integration-tests-safe
          base: main
          title: ci: add backend integration tests + workflow (safe)
          body: |
            Adds a safe testable server (server.testable.js), an integration test (Socket.IO + in-memory Mongo), Jest config, and a CI workflow to run backend integration tests. This variant does NOT overwrite your runtime server.js.
            - Includes required dev dependencies.
            - Removed redundant MongoDB service in CI.