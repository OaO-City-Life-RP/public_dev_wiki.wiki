## **Introduction**

This documentation provides a comprehensive guide to managing our Git workflow effectively, ensuring that development, testing, and deployment processes remain streamlined and error-free. The success of our project heavily depends on maintaining a robust and standardized approach to Git operations, which includes clear branching strategies, commit message conventions, and rules for code review and deployment.

By adhering to the practices outlined here, team members can collaborate efficiently, minimize conflicts, and maintain the stability of our production environment. This guide is designed to:

- Clarify the roles and purposes of different branches (`production`, `staging`, and personal branches).
- Enforce standardized commit messages to improve codebase clarity.
- Provide rules and best practices for testing and deploying code.
- Define the steps for creating pull requests and managing code reviews.

Whether you are working on bug fixes, new features, or experimental ideas, this document will help you understand where and how to commit your changes, ensuring that our development pipeline remains smooth and predictable.

---

## **Restricted Files and Approval Rules**

Certain files and scripts in the repository are highly sensitive and require Retro's explicit approval before making any changes. These files are critical to the server's functionality and stability, and unauthorized modifications can cause significant issues.

### **Restricted Files**

1. **`.github` Folder**
   - **Reason**: This folder contains the main files that handle automatic deployments and pushing changes to the server. Any changes here can disrupt the entire deployment process.
   - **Approval**: Changes to files in this folder must be reviewed and approved by Retro.

2. **`mVehicles` and `mGarage` Scripts**
   - **Reason**: These scripts are complex and tightly integrated with the server. Any untested modifications can break functionality and disrupt gameplay.
   - **Approval**: Any changes to these scripts require Retro's explicit approval.

3. **JSON Configuration Files (e.g., `dealership.json`)**
   - **Reason**: Configuration files control critical settings, and improper changes can lead to server instability or incorrect behavior.
   - **Approval**: Modifications to JSON files such as `dealership.json` must be approved by Retro.

4. **Additional Scripts**
   - More scripts will be added to this list as necessary. Developers should check with Retro before making changes to scripts not explicitly listed here.

---

## **Branch Overview**

### 1. **Production Branch** (`production`)
- **Purpose**: The live server uses this branch. Changes pushed here go directly to the city.
- **Rules**:
  - Only push to this branch when you are 100% sure the issue is fixed or the new content is ready.
  - **Never push experimental or untested changes to this branch.**
  
### 2. **Staging Branch** (`staging`)
- **Purpose**: Used for testing on the staging server.
- **Rules**:
  - All changes intended for testing must be pushed to this branch.
  - Changes are tested here before they are merged into `production`.

### 3. **Personal Branches** (Create Your Own Branch)
- **Purpose**: For experimental or ongoing work that is not ready to be tested or sent to production.
- **When to Use**:
  - If you are working on experimental features or significant changes that need extended testing.
  - When the changes are not intended to go to the `production` server anytime soon.
- **How to Create**:
  - Create your own branch and commit your work there.
  - Follow this guide for creating branches: [How to Create a Git Branch](https://www.youtube.com/watch?v=5Hxtb0r4Ndg).

---

## **Commit Standards**

From now on, all commits must follow the structured format described below. These standards help maintain consistency and clarity in the codebase.

### **Commit Examples**:

1. **Feature Addition**:
   ```
   feat(dealership):new dealership added
   ```
   **Explanation**: New feature for dealership where a new dealership was added.

2. **Tweaks**:
   ```
   tweak(multicharacter):adjusted character max count
   ```
   **Explanation**: Adjusted the maximum number of characters a player can have.

3. **Changes**:
   ```
   change(3407):gamebuild
   ```
   **Explanation**: Changed the game build of the server.

4. **Updates**:
   ```
   update(racing)
   ```
   **Explanation**: Updated the racing system. Specific changes are hidden.

5. **Refactor**:
   ```
   refactor(robberies)
   ```
   **Explanation**: Refactored the functionality of the robberies script.

6. **Additions**:
   ```
   add(client):stress implemented
   ```
   **Explanation**: Added stress mechanics for players.

7. **Reverts**:
   ```
   revert(targeting system on apartments)
   ```
   **Explanation**: Reverted changes to the targeting system for apartments.

8. **Removals**:
   ```
   remove(Loqin):Bad Script
   ```
   **Explanation**: Removed a script because it was deemed a bad script.

---

## **Development Workflow**

### Local Development
1. **Work Locally**: Begin by working on changes on your local machine.
   - Commit and test thoroughly in your local environment.
   - If you do not have the required licenses or setup, work directly on the staging server.

2. **Push to Staging**:
   - Once your changes are ready for testing, push them to the `staging` branch.
   - Ensure the changes work correctly on the staging server.

3. **Pull Requests**:
   - After successful testing, create a **Pull Request (PR)** to merge changes from `staging` to `production`.
   - Follow this guide on creating pull requests: [How to Create a Pull Request](https://www.youtube.com/watch?v=nCKdihvneS0).

---

## **Pushing Between Branches**

### Steps to Push Changes:
1. **Staging Branch**:
   - Push changes to the `staging` branch for testing.

2. **Production Branch**:
   - After successful testing on `staging`, create a PR to merge the changes into `production`.

3. **Review and Approval**:
   - PRs must be reviewed and approved by Retro before merging.

---

## **Important Rules and Disclaimers**

1. **NEVER Push to the `main` Branch**:
   - The `main` branch is reserved and should not be used for any development or testing.
   - Always use `staging` or `production` for relevant workflows, or create your own branch.

2. **Always Test Before Pushing to Production**:
   - All changes must go through the `staging` branch for thorough testing.
   - Only merge into `production` if the changes are confirmed to work.

3. **Use Pull Requests for All Merges**:
   - This ensures changes are tracked, reviewed, and approved by the team.

---

## **Summary**
- **Local Development**: Work locally and push to `staging` for testing.
- **Staging**: Use `staging` for testing on the staging server.
- **Production**: Use `production` only for finalized and tested changes.
- **Personal Branches**: Use a personal branch for experimental or ongoing work that is not ready for staging or production.
- **Pull Requests**: Always use PRs to merge changes between `staging` and `production`.
- **Commit Standards**: Follow the structured commit format to ensure clarity and consistency.
- **Restricted Files**: Obtain Retro's approval before making changes to sensitive files or scripts.

By adhering to these guidelines, we ensure a smooth workflow, minimize risks, and maintain a stable live environment.