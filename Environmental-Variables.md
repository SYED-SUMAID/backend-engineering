# Environment Variables

## Introduction

Environment variables are values stored outside an application's source code. They are used to manage configuration settings and sensitive information without directly writing them into the application.

In backend development, applications often require configuration values such as database URLs, API keys, secret keys and server ports.

Instead of hardcoding these values into the source code, developers use environment variables to keep configuration separate from the application logic.

This makes applications easier to configure, maintain and deploy across different environments.

## Why Are Environment Variables Used?

- **Security:** Keeps sensitive information such as passwords and API keys out of source code.
- **Configuration:** Allows developers to change application settings without modifying the code.
- **Environment Management:** Makes it easier to use different configurations for development, testing and production.
- **Maintainability:** Keeps application configuration separate from business logic.
- **Deployment:** Allows applications to receive configuration values from their hosting environment.

## Common Environment Variables

Some commonly used environment variables in backend applications include:

| Variable | Purpose |
|---|---|
| `DATABASE_URL` | Database connection string. |
| `SECRET_KEY` | Secret used for signing or verifying tokens. |
| `API_KEY` | API authentication key. |
| `PORT` | Port on which the application runs. |
| `DEBUG` | Enables or disables debug mode. |
| `ENVIRONMENT` | Defines the current application environment. |

## Using a .env File

A `.env` file is commonly used during development to store environment variables.

Example:

```env
DATABASE_URL=postgresql://user:password@localhost:5432/mydb
SECRET_KEY=your-secret-key
PORT=8000
DEBUG=True
```

The application can read these values instead of keeping them directly in the source code.

## Accessing Environment Variables in Python

Python provides a built-in `os` module to access environment variables.

```python
import os

database_url = os.getenv("DATABASE_URL")
secret_key = os.getenv("SECRET_KEY")
port = os.getenv("PORT", "8000")

print(port)
```

For loading values from a `.env` file during development, developers commonly use the `python-dotenv` package.

Install it using:

```bash
pip install python-dotenv
```

Example:

```python
import os
from dotenv import load_dotenv

load_dotenv()

database_url = os.getenv("DATABASE_URL")

print(database_url)
```

## Managing Secrets

Secrets are sensitive values used by applications to access protected resources.

Examples include:

- Database passwords.
- API keys.
- JWT signing keys.
- Cloud provider credentials.
- Third-party service tokens.

These values should never be committed to a public GitHub repository.

Some important practices:

- Add `.env` to `.gitignore`.
- Never hardcode passwords or secret keys.
- Use different credentials for development and production.
- Use a secrets manager for production applications.
- Restrict access to sensitive configuration values.
- Rotate credentials when they are exposed or compromised.

For production environments, tools such as AWS Secrets Manager, AWS Systems Manager Parameter Store and HashiCorp Vault can be used to manage secrets.

## Different Application Environments

Backend applications commonly run in different environments.

| Environment | Purpose |
|---|---|
| Development | Used for writing and testing code locally. |
| Testing | Used to verify application functionality. |
| Staging | Used to test the application before production deployment. |
| Production | The live environment accessed by actual users. |

Each environment may have different database connections, API keys and configuration settings.

## .gitignore Example

A `.gitignore` file prevents sensitive and unnecessary files from being uploaded to GitHub.

```gitignore
.env
.env.*
!.env.example
__pycache__/
venv/
```

An `.env.example` file can be committed to GitHub to show which configuration variables are required, without including their actual values.

Example:

```env
DATABASE_URL=
SECRET_KEY=
PORT=8000
DEBUG=False
```

## Conclusion

Environment variables help developers manage application configuration and sensitive information separately from source code.

They make backend applications easier to configure, maintain and deploy across different environments.

Proper secret management is also important for protecting application credentials and preventing unauthorized access.

## References

- [Python – os Module](https://docs.python.org/3/library/os.html)
- [python-dotenv](https://pypi.org/project/python-dotenv/)
- [AWS Secrets Manager](https://docs.aws.amazon.com/secretsmanager/)
- [HashiCorp Vault](https://developer.hashicorp.com/vault/docs)