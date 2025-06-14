Welcome to the official documentation for **Laravel Setanjo** - a powerful multi-tenant settings package for Laravel applications.

## 🚀 Overview

A powerful Laravel package for managing application settings and configurations. Store global application settings or model-specific configurations (user preferences, company settings, etc.) with automatic type casting, caching, and a clean API. Perfect for feature flags, A/B testing, user preferences, and dynamic configuration management.

**Note**: This package does **not** provide multi-tenancy features for your application. However, if your Laravel project already has multi-tenancy implemented, this package can store tenant-specific settings alongside your existing tenant architecture.

### Key Features

-   🏢 **Multi-Tenant Ready**: Works with existing multi-tenant applications
-   🗃️ **Model-Specific Settings**: Store settings for any Eloquent model (User, Company, etc.)
-   🏛️ **Global Settings**: Application-wide settings without model scope
-   ⚡ **Caching**: Optional caching with configurable cache store
-   🔒 **Validation**: Validate models and prevent unauthorized access
-   📦 **Clean API**: Simple, intuitive API for setting and retrieving values
-   🧪 **Fully Tested**: Comprehensive test suite included
-   ✅ **Type Safety**: Automatic type detection and conversion

### Use Cases

- **User Preferences**: Theme, language, notification settings
- **Application Configuration**: Feature flags, API limits, maintenance mode
- **Multi-Tenant SaaS**: Per-organization/company settings
- **A/B Testing**: Dynamic feature toggles per user/tenant
- **Dynamic Configuration**: Runtime application behavior changes

## 🤝 Community
- [Contributing Guidelines](https://github.com/ahs12/laravel-setanjo/blob/main/CONTRIBUTING.md)
- [Issue Tracker](https://github.com/ahs12/laravel-setanjo/issues)
- [Discussions](https://github.com/ahs12/laravel-setanjo/discussions)

## 📄 License

Laravel Setanjo is open-source software licensed under the [MIT License](https://github.com/ahs12/laravel-setanjo/blob/main/LICENSE.md).

