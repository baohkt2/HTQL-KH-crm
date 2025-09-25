# VTiger CRM Docker Deployment

## Building and running your application

When you're ready, start your VTiger CRM application by running:
```bash
docker compose up --build
```

Your application will be available at http://localhost:8080.

The setup includes:
- **VTiger CRM Application**: Running on port 8080
- **MySQL Database**: Running on port 3306 with the following credentials:
  - Database: vtiger
  - Username: vtiger
  - Password: vtiger123
  - Root password: root123
- **phpMyAdmin**: Running on port 8081 for database management

## First-time setup

1. Access http://localhost:8080 in your browser
2. Follow the VTiger installation wizard
3. Use the following database configuration:
   - Database Type: MySQL
   - Host Name: db
   - Database Name: vtiger
   - User Name: vtiger
   - Password: vtiger123

## PHP extensions

The Dockerfile includes all necessary PHP extensions for VTiger CRM:
- mysqli, pdo, pdo_mysql (database connectivity)
- gd (image processing)
- imap (email functionality)
- zip (file compression)
- intl (internationalization)
- xml, mbstring (text processing)
- curl (HTTP requests)
- bcmath (arbitrary precision mathematics)

## Data persistence

The following directories are mounted as volumes to persist data:
- Database data in `db-data` volume
- VTiger storage in `vtiger-storage` volume
- Cache in `vtiger-cache` volume
- Logs in `vtiger-logs` volume
- User privileges in `vtiger-user-privileges` volume

## Database Management

You can manage your MySQL database using phpMyAdmin:
- **phpMyAdmin URL**: http://localhost:8081
- **Login credentials**: Use the same database credentials (vtiger/vtiger123) or root credentials (root/root123)

## Deploying your application to the cloud

First, build your image, e.g.: `docker build -t vtiger-crm .`.
If your cloud uses a different CPU architecture than your development
machine (e.g., you are on a Mac M1 and your cloud provider is amd64),
you'll want to build the image for that platform, e.g.:
`docker build --platform=linux/amd64 -t vtiger-crm .`.

Then, push it to your registry, e.g. `docker push myregistry.com/vtiger-crm`.

Consult Docker's [getting started](https://docs.docker.com/go/get-started-sharing/)
docs for more detail on building and pushing.

## Troubleshooting

- If you encounter permission issues, ensure the directories have proper write permissions
- Check the logs with `docker compose logs server` for application logs
- Check database logs with `docker compose logs db` for database issues