# Setup Guide

## Prerequisites

Before starting the workshop, ensure you have:
- Access to Databricks workspace (`INT-MUL-DEV-DBXFactory`)
- GitHub account
- Basic SQL knowledge
- Python knowledge helpful but not required

---

## 🔐 Required Access Permissions

**Important**: New learners must request access permissions from **Tamas Marczin** or **Simon Nagy** to be granted access to the pre-created catalog.

### Pre-configured Resources
- **Shared Catalog**: `factory` (pre-created for all learners)
- **Personal Schemas**: Learners create schemas under catalog using `firstname_lastname` convention
- **Workspace**: `INT-MUL-DEV-DBXFactory`
- **Storage Layer**: ADLS with NYC Air Quality dataset at `/Volumes/factory/ext/external/nyc_air_quality.json`
  - ⚠️ **Note**: This dataset contains **intentional data quality issues** for teaching purposes (typos, whitespace, missing values, date format inconsistencies, wrong data types)

### Required Permissions
- Unity Catalog: `USE CATALOG` on `factory`
- Table Operations: `CREATE`, `SELECT`, `MODIFY` on personal schemas

---

## 🔗 Connecting GitHub to Databricks

To work with notebooks stored in GitHub, you need to connect your Databricks workspace to your GitHub repository using a Personal Access Token (PAT).

> **Note**: Databricks now uses "Git folders" instead of "Repos" in the UI. This is the same functionality with a more flexible interface that allows you to organize Git-backed folders anywhere in your workspace.

### Step 1: Generate GitHub Personal Access Token

1. **Go to GitHub Settings**
   - Navigate to [GitHub](https://github.com)
   - Click your profile picture (top right) → **Settings**

2. **Access Developer Settings**
   - Scroll down in left sidebar → **Developer settings**
   - Click **Personal access tokens** → **Tokens (classic)**

3. **Generate New Token**
   - Click **Generate new token** → **Generate new token (classic)**
   - Add a note (e.g., "Databricks Workshop Access")
   - Set expiration (recommended: 90 days)

4. **Select Scopes**
   - ✅ `repo` (Full control of private repositories)
     - Includes: `repo:status`, `repo_deployment`, `public_repo`, `repo:invite`, `security_events`
   - ✅ `workflow` (Update GitHub Action workflows)
   - ✅ `read:org` (Read org and team membership)

5. **Generate and Copy Token**
   - Click **Generate token** at bottom
   - ⚠️ **IMPORTANT**: Copy the token immediately - you won't see it again!
   - Store it securely (e.g., password manager)

### Step 2: Configure Databricks Git Integration

1. **Open Databricks Workspace**
   - Navigate to your Databricks workspace: `INT-MUL-DEV-DBXFactory`

2. **Access User Settings**
   - Click your username (top right) → **User Settings**

3. **Add Git Provider**
   - Go to **Git Integration** tab (or **Developer** tab, depending on your Databricks version)
   - Under **Git providers**, click **Add**
   - Select **GitHub** as provider
   - Enter your **GitHub username**
   - Paste your **Personal Access Token** (from Step 1)
   - Click **Save**

### Step 3: Create Git Folder in Databricks

1. **Navigate to Workspace**
   - In Databricks sidebar, click **Workspace** → **Users** → your email folder

2. **Create Git Folder**
   - Right-click in your user directory or click the **⋮** menu
   - Select **Create** → **Git folder**
   - Enter repository URL: `https://github.com/Hiflylabs/internal-databricks-fundamentals`
   - Choose a folder name (e.g., `databricks_factory`)
   - Click **Create Git folder**

3. **Verify Connection**
   - You should see your repository files in the Git folder
   - The folder will have a Git icon indicator
   - Navigate to the workshop notebooks (`databricks_factory_setup.sql`, etc.)
   - Path: `/Workspace/Users/<your-email>/databricks_factory/src/`

> **Migration Note**: If you previously used the `/Repos` directory, your existing repos still work and can be found at `/Workspace/Repos/`. However, new Git folders should be created under `/Workspace/Users/<your-email>/` for better organization.

### Step 4: Working with Git in Databricks

**Access Git Operations:**
- Right-click on your Git folder → See Git options
- Or click the Git branch name at the top of any file in the Git folder
- Or use the Git panel in the sidebar

**Pull Latest Changes:**
- Right-click Git folder → **Git** → **Pull**
- Or click branch name → **Pull** → Confirm

**Create Branch:**
- Right-click Git folder → **Git** → **Create branch**
- Or click branch name → **Create branch**
- Name: `firstname_lastname` (your personal branch)
- Click **Create**

**Commit Changes:**
- Make edits to notebooks
- Right-click Git folder → **Git** → **Commit and push**
- Or click branch name → **Commit and push**
- Add commit message
- Select files to commit
- Click **Commit and Push**

**Switch Branches:**
- Right-click Git folder → **Git** → **Change branch**
- Or click branch name → **Change branch**
- Select branch from dropdown

> **Tip**: Git folders require `CAN_MANAGE` permission to perform Git operations. If you can't see Git options, contact your workspace admin.

---

## 🏗️ Personal Workspace Setup

### Objective: Create personal Unity Catalog workspace for hands-on learning

### Tasks & Deliverables

- [ ] **Personal Schema Creation**  
  - *Deliverable*: `firstname_lastname` schema created under `factory` catalog
  - *Verification*: `SHOW SCHEMAS LIKE 'firstname_lastname'`

- [ ] **Permissions Verification**  
  - *Deliverable*: Confirm CREATE TABLE and SELECT permissions
  - *Test*: Create and query a test table

- [ ] **Data Source Location**  
  - *Deliverable*: Document ADLS path to NYC Air Quality JSON files
  - *Path*: `abfss://...` (provided in notebook)

### Getting Started

1. **Open Setup Notebook**
   ```
   File: databricks_factory_setup.sql
   ```

2. **Replace Placeholder**
   - Find: `[firstname_lastname]`
   - Replace with: Your actual name (e.g., `werner_herzog`)
   - ⚠️ Use underscores, all lowercase, no spaces

3. **Run All Cells**
   - Execute each cell sequentially
   - Verify output after each step

4. **Verify Schema Creation**
   ```sql
   SHOW SCHEMAS LIKE 'firstname_lastname';
   ```

5. **Test Permissions**
   ```sql
   CREATE TABLE firstname_lastname.test_table (id INT, name STRING);
   SELECT * FROM firstname_lastname.test_table;
   DROP TABLE firstname_lastname.test_table;
   ```

### Outcome
✅ You now have an isolated workspace ready for data ingestion

---

## 🎯 Next Steps

Once setup is complete, proceed to:
- [Bronze Layer →](./bronze.md) - Learn 4 different data ingestion methods

---

## 🆘 Troubleshooting

### GitHub Token Issues
- **Token expired**: Generate a new token with same scopes
- **Wrong permissions**: Ensure `repo` scope is selected
- **Token not working**: Check for typos, regenerate if needed

### Databricks Connection Issues
- **Can't create Git folder**: Verify Git integration is configured in User Settings
- **Authentication failed**: Re-add GitHub provider with new token
- **Can't see files**: Ensure repository URL is correct
- **Git operations disabled**: Request `CAN_MANAGE` permission for your workspace folder
- **Old Repos still visible**: Existing `/Repos` folders still work at `/Workspace/Repos/`, but create new ones under `/Workspace/Users/<your-email>/`

### Schema Creation Issues
- **Permission denied**: Contact Tamas Marczin or Simon Nagy
- **Schema already exists**: Verify name uniqueness (try `firstname_lastname_v2`)
- **Catalog not found**: Check workspace and catalog access

### Getting Help
- Create GitHub issues for technical problems
- Use team channels for discussions and collaboration
- Schedule office hours for one-on-one help

---

**Ready to start ingesting data?** → [Bronze Layer Guide](./bronze.md) 🚀
