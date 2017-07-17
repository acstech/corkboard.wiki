# Dev Tools

- API Layer Language: Go
- Image Storage Interface: AWS S3
- Database: Couchbase

# Environment Variables
A .env file should include the following environment variables to connect to your local CouchBase server for document storage.

- CB_CONNECTION: CouchBase connection string (e.g. "couchbase://localhost")
- CB_BUCKET: Name of your CouchBase data bucket
- CB_PRIVATE_RSA: Name of file of private RSA key in PEM format (If this is missing, one should be automatically generated)
- CB_PORT: API port number for server connection
- CB_ENVIRONMENT: Tells API what stage you are working in for AWS storage configuration; "dev" if working in development



# Minimum Data Standards

- Passwords must be at least 8 characters long
- Email addresses must be in the following format: "a@a.b", where "a" is at least one character and "b" is at least two characters.
- Phone numbers must be entered in the following format: "(123) - 123-1234"