# Environment Variables
A .env file should include the following environment variables to instantiate a CouchBase server for document storage. No bucket password necessary.


- CB_CONNECTION=couchbase://localhost
- CB_BUCKET=default
- CB_PRIVATE_RSA=id_rsa (optional)
- CB_PORT=8080
- CB_ENVIRONMENT=dev


# Tools

- API Layer Language: Go
- Image Storage Interface: Amazon S3
- Database: Couchbase
- Front End SPA: Vue.JS