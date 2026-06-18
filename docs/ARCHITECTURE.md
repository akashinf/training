# System Architecture

## Power Transformer ERP System

### Overview

The system follows a three-tier architecture:

```
┌─────────────────────────────┐
│   Frontend (React)  │
│  - Dashboard        │
│  - Asset Mgmt       │
│  - BOM Mgmt         │
│  - CAPA Module      │
└─────────────────┬───────────┘
         │ (HTTP/REST)
         ↓
┌─────────────────────────────┐
│ Backend (Node.js)   │
│ - Express Server    │
│ - API Routes        │
│ - Business Logic    │
│ - Authentication    │
└─────────────────┬───────────┘
         │ (SQL)
         ↓
┌─────────────────────────────┐
│   MySQL Database    │
│ - Users             │
│ - Assets            │
│ - BOM               │
│ - CAPA              │
└─────────────────────────────┘
```

### Frontend Architecture

- **Framework**: React.js 18
- **UI Library**: Ant Design
- **Routing**: React Router v6
- **HTTP Client**: Axios
- **State Management**: React Hooks

### Backend Architecture

- **Framework**: Express.js
- **ORM**: Sequelize (recommended for future implementation)
- **Authentication**: JWT
- **Validation**: Express Validator
- **File Upload**: Multer

### Database Schema

See `database/schema.sql` for complete schema definition.

### Key Modules

1. **Asset Management**: Track and manage power transformer assets
2. **BOM Management**: Manage Bill of Materials for components
3. **CAPA Module**: Track Corrective and Preventive Actions
4. **Maintenance History**: Record maintenance activities
