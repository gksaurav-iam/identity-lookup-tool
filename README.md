# identity-lookup-tool

A Python-based CLI tool to query and correlate identity data across multiple IAM backends — designed for IAM analysts and engineers who need fast, unified identity lookups without logging into multiple consoles.

---

## 🎯 Purpose

In large enterprise environments, identity data is spread across multiple systems — Active Directory, SailPoint IDN, Entra ID, and HR sources. This tool provides a single command-line interface to query them all and return a unified identity view.

---

## 📁 Structure

```
identity-lookup-tool/
│
├── lookup.py                   # Main entry point — CLI interface
│
├── connectors/
│   ├── base_connector.py       # Abstract base class for all connectors
│   ├── sailpoint_connector.py  # SailPoint IDN V3 API connector
│   ├── activedir_connector.py  # Active Directory / LDAP connector
│   └── entra_connector.py      # Microsoft Entra ID (Azure AD) connector
│
├── models/
│   └── identity.py             # Unified identity data model
│
├── utils/
│   ├── config.py               # Config loader from .env
│   ├── formatter.py            # Output formatting (table / JSON)
│   └── logger.py               # Logging utility
│
├── config/
│   └── config.yaml.example     # Example configuration file
│
├── requirements.txt
├── .env.example
└── README.md
```

---

## ⚙️ Setup

### Prerequisites
- Python 3.8+
- Network access to configured identity backends

### Install
```bash
git clone https://github.com/gksaurav/identity-lookup-tool.git
cd identity-lookup-tool
pip install -r requirements.txt
```

### Configure
```bash
cp .env.example .env
# Edit .env with your backend credentials and endpoints
```

---

## 🚀 Usage

### Look up an identity by email
```bash
python lookup.py --email john.doe@company.com
```

### Look up by employee ID
```bash
python lookup.py --empid EMP12345
```

### Look up by username
```bash
python lookup.py --username jdoe
```

### Output as JSON
```bash
python lookup.py --email john.doe@company.com --format json
```

### Query a specific backend only
```bash
python lookup.py --email john.doe@company.com --source sailpoint
python lookup.py --email john.doe@company.com --source activedirectory
```

---

## 📋 Sample Output

```
──────────────────────────────────────────────
  IDENTITY LOOKUP RESULT
──────────────────────────────────────────────
  Display Name   : John Doe
  Email          : john.doe@company.com
  Employee ID    : EMP12345
  Status         : Active
  Department     : Finance
  Manager        : Jane Smith

  SOURCES FOUND IN:
  ✔  SailPoint IDN       — Active | Last Aggregated: 2024-11-01
  ✔  Active Directory    — Enabled | Last Logon: 2024-10-30
  ✔  Entra ID            — Active | MFA Enabled: Yes

  ENTITLEMENTS (SailPoint IDN):
  • Finance_ReadOnly
  • SAP_Finance_User
  • Concur_Standard_User
──────────────────────────────────────────────
```

---

## 🔒 Security Notes

- All credentials stored in `.env` — never committed to version control
- `.env` and `config/` with secrets are in `.gitignore`
- Tool is read-only — no write operations to any backend
- Designed for use by IAM operations team members with appropriate access

---

## 📄 Requirements

```
requests
python-dotenv
ldap3
msal
tabulate
pyyaml
```

---

*Sanitized for public sharing. All internal endpoints, credentials, and tenant-specific data removed.*
