# PostMart

A Django-based e-commerce platform that allows manufacturers to list products and users to browse them.

## Features

- **User Authentication**: Custom user model with registration, login, and logout functionality
- **Role-Based Access**: Two user types - Manufacturers and regular Users
- **Product Management**: Manufacturers can add and manage products
- **Responsive Design**: Bootstrap 4.5 for mobile-friendly UI

## Tech Stack

- Python 3.x
- Django 5.0.6
- SQLite (default database)
- Bootstrap 4.5.2

### User Types

The application supports two user types defined in `accounts/models.py`:

| Type | Description |
|------|-------------|
| `manufacturer` | Can add and manage products |
| `user` | Can browse and view products |

### Key Settings

| Setting | Value |
|---------|-------|
| `AUTH_USER_MODEL` | `accounts.CustomUser` |
| `LOGIN_REDIRECT_URL` | `home` |
| `LOGOUT_REDIRECT_URL` | `home` |
| `MEDIA_URL` | `/media/` |

## URL Routes

| Path | Name | Description |
|------|------|-------------|
| `/` | `home` | Home page (login required) |
| `/admin/` | - | Django admin panel |
| `/accounts/register/` | `register` | User registration |
| `/accounts/login/` | `login` | User login |
| `/accounts/logout/` | `logout` | User logout |
| `/products/` | - | Product-related views |

## Usage

### For Manufacturers
1. Register with user type "Manufacturer"
2. Login to access the dashboard
3. Use "Add Product" to list new products

### For Users
1. Register with user type "User"
2. Login to browse available products
3. View product listings

## Development Notes

- Debug mode is enabled by default (`DEBUG = True`)
- Uses SQLite database for development
- Static files served from `/static/`
- Media files served from `/media/`

## Security Considerations

Before deploying to production:

1. Change `SECRET_KEY` in `settings.py`
2. Set `DEBUG = False`
3. Configure `ALLOWED_HOSTS`
4. Use a production-grade database (PostgreSQL recommended)
5. Set up proper static file serving

## License

This project is open source and available under the [MIT License](LICENSE).
