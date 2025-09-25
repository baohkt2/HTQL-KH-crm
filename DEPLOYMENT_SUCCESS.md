# VTiger CRM Docker Deployment - Quick Setup Guide

## 🚀 Deployment Status: SUCCESS ✅

Your VTiger CRM application has been successfully deployed in Docker!

## 📋 Access Information

- **VTiger CRM Application**: http://localhost:8080
- **phpMyAdmin (Database Management)**: http://localhost:8081
- **MySQL Database**: localhost:3306

## 🔐 Database Credentials

- **Host**: db (internal) / localhost (external)
- **Database Name**: vtiger
- **Username**: vtiger
- **Password**: vtiger123
- **Root Password**: root123

## 🎯 Next Steps

1. **Access the Application**: Open your web browser and go to http://localhost:8080

2. **Complete Installation**: Follow the VTiger installation wizard:
   - Choose your language
   - Accept the license agreement
   - Configure database connection using the credentials above
   - Create your admin user account
   - Complete the installation

3. **Database Configuration in Setup**:
   ```
   Database Type: MySQL
   Host Name: db
   Database Name: vtiger
   User Name: vtiger
   Password: vtiger123
   ```

4. **Manage Database** (Optional): Access phpMyAdmin at http://localhost:8081
   - Login with: vtiger / vtiger123 (or root / root123)
   - View and manage your VTiger database tables
   - Run SQL queries, import/export data, etc.

## 🛠️ Container Management

### Start the application:
```bash
docker compose up -d
```

### Stop the application:
```bash
docker compose down
```

### View logs:
```bash
docker compose logs -f server    # VTiger logs
docker compose logs -f db        # Database logs
```

### Restart containers:
```bash
docker compose restart
```

## 📊 Container Status

- ✅ **vtigercrm-server-1**: Running on port 8080
- ✅ **vtigercrm-db-1**: Running on port 3306 (healthy)
- ✅ **vtigercrm-phpmyadmin-1**: Running on port 8081

## 💾 Data Persistence

The following data is persisted in Docker volumes:
- Database data: `vtigercrm_db-data`
- VTiger storage: `vtigercrm_vtiger-storage`
- Cache: `vtigercrm_vtiger-cache`
- Logs: `vtigercrm_vtiger-logs`
- User privileges: `vtigercrm_vtiger-user-privileges`

## 🔧 Configuration

The deployment includes:
- PHP 8.3 with Apache
- MySQL 8.0
- Required PHP extensions: mysqli, pdo, gd, zip, intl, xml, mbstring, curl, bcmath
- Proper file permissions
- Volume mounts for data persistence

## 🎉 You're all set!

Navigate to http://localhost:8080 to begin setting up your VTiger CRM system.