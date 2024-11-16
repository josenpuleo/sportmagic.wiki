## **For Developers: Setup and Development Guide**

### **Step 1: Prerequisites**
Before contributing, ensure you have:
- **Node.js** (v18.x or later) installed.
- **Git** for version control.
- Access to the SportMagic repository.

### **Step 2: Local Setup**
1. Clone the repository:
   ```bash
   git clone https://github.com/YOUR-USERNAME/sportmagic.git
   cd sportmagic
   ```
2. Switch to the relevant branch:
   ```bash
   git checkout site-app
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Start the development server:
   ```bash
   npm run dev
   ```
   The app should now be running locally. Open your browser and visit `http://localhost:3000`.

### **Step 3: Environment Configuration**
1. Create a `.env.local` file in the root directory.
2. Add the following variables (example):
   ```
   NEXT_PUBLIC_CRYPTO_PROJECT_ID=your_project_id
   NEXT_PUBLIC_CHAIN_ID=137
   ```
   Replace these values with the actual project ID and Polygon chain details.

---

### **Step 4: Testing**
1. Run all tests locally before committing:
   ```bash
   npm test
   ```
2. Use GitHub Actions workflows to ensure CI/CD pipeline checks pass.

---

### **Step 5: Code Standards**
- Follow the coding style defined in the project’s `.eslintrc.js` and `.prettierrc` files.
- Write clear and concise commit messages:
  ```bash
  git commit -m "Fix: Resolved wallet connection issue on Polygon"
  ```

---

### **Step 6: Smart Contract Interaction**
If working with smart contracts:
1. Use the `wagmi` or `ethers.js` libraries to interact with blockchain assets.
2. Refer to the [Smart Contract Documentation](https://docs.sportmagic.org/) for contract addresses and ABIs.

---

### **Step 7: Deployment**
- Follow deployment guidelines in the [Deployment Wiki Page](https://github.com/josenpuleo/sportmagic/wiki).
- All changes must go through peer review and approval before deployment.

---

## **Join the Developer Community**
- Discuss your ideas in our [Developer Forum](https://sportmagic.org/).
- Reach out for support in our dedicated [Developer Discord Channel](https://discord.gg/s6RnXCR8).

---