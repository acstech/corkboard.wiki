# Dev Tools

- API Layer Language: Go
- Image Storage Interface: Amazon S3
- Database: Couchbase
- Front End SPA: Vue.JS

# Environment Variables
A .env file should include the following environment variables to instantiate a CouchBase server for document storage. No bucket password necessary.


- CB_CONNECTION=couchbase://localhost
- CB_BUCKET=default
- CB_PRIVATE_RSA=id_rsa (optional)
- CB_PORT=8080
- CB_ENVIRONMENT=dev



# Data Standards

- Passwords must be at least 7 characters long
- Email addresses must be in the following format: "a@a.b", where "a" is at least one character and "b" is at least two characters.
- Phone numbers must be entered in the following format: "(123) - 123-1234"