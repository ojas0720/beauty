# Dairy Farm Shop Management System (DFSMS)

A comprehensive web-based management system designed for dairy farm shops to manage products, inventory, sales, and generate invoices efficiently.

## Features

### Product Management
- Add, edit, and manage dairy products
- Categorize products (Milk, Butter, Bread, Paneer, Ghee, etc.)
- Track product pricing and company information
- Real-time product search functionality

### Category Management
- Create and manage product categories
- Assign category codes for easy identification
- Edit and organize categories

### Company Management
- Maintain database of dairy product companies
- Track multiple suppliers (Amul, Mother Dairy, Patanjali, etc.)
- Easy company addition and management

### Invoice Generation
- Generate professional invoices for customer purchases
- Automatic invoice numbering
- Customer details tracking (name, contact number)
- Multiple payment modes (Cash, Card, etc.)
- Print-ready invoice format

### Sales Reporting
- Dashboard with real-time sales statistics
- Total sales tracking
- Last 7 days sales report
- Yesterday's sales summary
- Today's sales overview
- Date-range based sales reports
- Between dates sales analysis

### Dashboard Analytics
- Listed categories count
- Listed companies count
- Listed products count
- Total sales till date
- Weekly sales overview
- Daily sales tracking

### User Management
- Secure admin login system
- Password protection (MD5 encryption)
- Profile management
- Change password functionality
- Session-based authentication

## Technology Stack

- **Frontend**: HTML5, CSS3, JavaScript, Bootstrap 4
- **Backend**: PHP
- **Database**: MySQL (MariaDB)
- **Libraries**: 
  - jQuery
  - DataTables (for data management)
  - Owl Carousel (for image sliders)
  - Feather Icons
  - ApexCharts (for analytics)
  - jVectorMap

## Prerequisites

- PHP 7.4 or higher
- MySQL 5.7 or higher / MariaDB 10.4 or higher
- Apache/Nginx web server
- Web browser (Chrome, Firefox, Safari, Edge)

## Installation

### 1. Clone the Repository
```bash
git clone https://github.com/yourusername/dairy-farm-shop-management-system.git
cd dairy-farm-shop-management-system
```

### 2. Database Setup
1. Create a new database named `dfsms`
2. Import the SQL file:
   ```bash
   mysql -u root -p dfsms < "SQL File/dfsms.sql"
   ```
   Or use phpMyAdmin to import `SQL File/dfsms.sql`

### 3. Configure Database Connection
Edit `dfsms/includes/config.php` and update the database credentials:
```php
$con=mysqli_connect("localhost", "your_username", "your_password", "dfsms");
```

### 4. Deploy to Web Server
- Copy the `dfsms` folder to your web server's document root
- For XAMPP: `C:/xampp/htdocs/`
- For WAMP: `C:/wamp64/www/`
- For Linux: `/var/www/html/`

### 5. Access the Application
Open your browser and navigate to:
```
http://localhost/dfsms/
```

## Default Login Credentials

- **Username**: `admin`
- **Password**: `Test@123`

> **Important**: Change the default password after first login for security purposes.

## Project Structure

```
dairy-farm-shop-management-system/
├── dfsms/
│   ├── dist/                  # Compiled CSS/JS assets
│   ├── includes/              # PHP includes
│   │   ├── config.php        # Database configuration
│   │   ├── navbar.php        # Navigation bar
│   │   ├── sidebar.php       # Sidebar menu
│   │   └── footer.php        # Footer
│   ├── src/                   # Source SCSS files
│   ├── vendors/               # Third-party libraries
│   ├── index.php             # Login page
│   ├── dashboard.php         # Main dashboard
│   ├── add-category.php      # Add category
│   ├── add-company.php       # Add company
│   ├── add-product.php       # Add product
│   ├── manage-categories.php # Manage categories
│   ├── manage-companies.php  # Manage companies
│   ├── manage-products.php   # Manage products
│   ├── invoice.php           # Generate invoice
│   ├── invoices.php          # View all invoices
│   ├── sales-report-ds.php   # Sales report date selection
│   ├── sales-report-details.php # Sales report details
│   ├── bwdate-report-ds.php  # Between dates report
│   ├── search-product.php    # Product search
│   ├── profile.php           # User profile
│   ├── change-password.php   # Change password
│   └── logout.php            # Logout
└── SQL File/
    └── dfsms.sql             # Database schema and sample data
```

## Database Schema

### Tables
- **tbladmin**: Admin user credentials and information
- **tblcategory**: Product categories
- **tblcompany**: Dairy product companies/suppliers
- **tblproducts**: Product inventory with pricing
- **tblorders**: Customer orders and invoice details

## Usage

### Adding a Product
1. Navigate to **Product** > **Add Product**
2. Select category and company
3. Enter product name and price
4. Click Submit

### Generating an Invoice
1. Go to **Invoice** > **Add Invoice**
2. Search and select products
3. Enter quantity for each product
4. Add customer details
5. Select payment mode
6. Generate invoice

### Viewing Reports
1. Navigate to **Reports** > **Sales Report**
2. Select date range
3. View detailed sales analysis
4. Export or print reports

## Security Features

- Session-based authentication
- Password encryption (MD5)
- SQL injection prevention (prepared statements recommended)
- Logout functionality
- Session timeout handling

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

For support, email your-email@example.com or open an issue in the GitHub repository.

## Acknowledgments

- Bootstrap 4 for responsive design
- DataTables for data management
- Feather Icons for beautiful icons
- All open-source contributors

## Screenshots

### Dashboard
The main dashboard displays key metrics including total categories, companies, products, and sales analytics.

### Invoice Generation
Professional invoice generation with customer details, product information, and automatic calculations.

### Sales Reports
Comprehensive sales reporting with date range selection and detailed analytics.

---

**Note**: This is a demonstration project. For production use, implement additional security measures including:
- Use prepared statements for all database queries
- Implement stronger password hashing (bcrypt/Argon2)
- Add CSRF protection
- Enable HTTPS
- Implement input validation and sanitization
- Add user role management
- Regular security audits
