### **Commit Message Labeling Guide**

When writing commit messages, use specific prefixes to label the type of change. These labels will help automate the generation of release notes. We'll only allow the following labels:

- **Feature Commits** (`feat:`)
- **Bug Fix Commits** (`fix:`)
- **Documentation Commits** (`docs:`)
- **Chore Commits** (`chore:`)
- **Improvements** (`improvement:`)
- **Security Commits** (`security:`)

### **Allowed Commit Labels and Their Usage**

1. **Feature Commits**:
   - **Label**: `feat:`
   - **Purpose**: For adding new features or functionalities to the project.
   - **Example**:
     ```bash
     feat: add user authentication module
     feat: implement new notification system
     ```

2. **Bug Fix Commits**:
   - **Label**: `fix:`
   - **Purpose**: For fixing bugs or issues that were identified in the project.
   - **Example**:
     ```bash
     fix: resolve null pointer exception in user profile page
     fix: correct issue with incorrect password validation
     ```

3. **Documentation Commits**:
   - **Label**: `docs:`
   - **Purpose**: For changes related to documentation (e.g., README, inline comments).
   - **Example**:
     ```bash
     docs: update README to include new setup instructions
     docs: add usage example for the new API endpoint
     ```

4. **Chore Commits**:
   - **Label**: `chore:`
   - **Purpose**: For maintenance tasks that don't affect the app's functionality (e.g., refactoring code, cleaning up unused files, upgrading dependencies).
   - **Example**:
     ```bash
     chore: remove deprecated code and unused imports
     chore: upgrade Gradle to version 7.0
     ```

5. **Improvements**:
   - **Label**: `improvement:`
   - **Purpose**: For enhancing existing features or performance improvements.
   - **Example**:
     ```bash
     improvement: optimize image loading performance
     improvement: refactor login form for better UX
     ```

6. **Security Fixes**:
   - **Label**: `security:`
   - **Purpose**: For security-related changes like fixing vulnerabilities, adding encryption, etc.
   - **Example**:
     ```bash
     security: patch XSS vulnerability in user input form
     security: upgrade third-party library to fix known vulnerability
     ```

---

### **How to Write Commit Messages Using Labels**

When you create a commit, always start your message with one of the allowed labels followed by a short description of the change. The label should be followed by a colon (`:`), and then a concise description of the change. The message should be written in the **imperative mood**, which is common in commit messages.

#### **General Format**:
```bash
<label>: <short description of the change>
```

### **Examples of Valid Commit Messages**:

1. **Feature Commit**:
   ```bash
   feat: add support for dark mode in settings page
   ```

2. **Bug Fix Commit**:
   ```bash
   fix: resolve issue where the cart was empty after adding items
   ```

3. **Documentation Commit**:
   ```bash
   docs: update README with instructions for local development
   ```

4. **Chore Commit**:
   ```bash
   chore: remove unused configuration files
   ```

5. **Improvement Commit**:
   ```bash
   improvement: refactor API response handling for faster processing
   ```

6. **Security Commit**:
   ```bash
   security: fix SQL injection vulnerability in user authentication query
   ```

---

### **How This Affects the GitHub Actions Workflow**

The **GitHub Actions workflow** will automatically:

1. **Filter commits**:
   - Only commits with messages that start with one of the allowed labels (`feat:`, `fix:`, `docs:`, `chore:`, `improvement:`, `security:`) will be included in the release notes.
   
2. **Generate Release Notes**:
   - The release notes will be generated based on commits that match the allowed labels. This ensures that only **relevant changes** (features, fixes, improvements, etc.) are included in the release notes.

3. **Ignore Invalid Commit Messages**:
   - Commits without the correct labels (e.g., commit messages starting with `style:`, `test:`, or any other label not in the allowed list) will **not** be included in the release notes but will not affect the pipeline’s execution.
   
4. **Allow Continuous Integration**:
   - The workflow will continue to run, even if some commits don’t match the allowed labels, so the pipeline doesn’t fail due to invalid commit messages.

---

### **Example Release Notes Generated from Valid Commits**:

If the following commits are made:

```bash
feat: add new authentication method
fix: resolve login page bug
docs: update README with API usage examples
chore: update build.gradle to include new dependencies
improvement: refactor user profile page for better performance
security: patch critical vulnerability in session management
```

The generated release notes will look like this:

```
Release Notes:

- **Feature**: Add new authentication method
- **Fix**: Resolve login page bug
- **Docs**: Update README with API usage examples
- **Chore**: Update build.gradle to include new dependencies
- **Improvement**: Refactor user profile page for better performance
- **Security**: Patch critical vulnerability in session management
```

### **Conclusion**

- **Only include relevant commits** in the release notes, based on labels like `feat:`, `fix:`, `docs:`, `chore:`, `improvement:`, and `security:`.
- **By enforcing consistent commit messages** with the correct labels, you help automate and streamline the release process, ensuring that only meaningful changes are included in your release notes.
