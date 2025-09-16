# EasyBuy
    EasyBuy is an open-source Taobao affiliate system that supports both PC and mobile browsing, as well as WeChat integration. It is developed based on the world’s most popular PHP framework, Laravel, with the backend built using Laravel-Admin, providing a more convenient and secure web application development experience. It features a brand-new architecture design and namespace mechanism.

# Main Features:
    Coupons, Tao Codes, TaoDianJin, backend product updates, WeChat support, automatic single product updates, affiliate selection import, keyword extraction
       
# Installation

    $ cd EasyBuy 
    
    $ cp .example.env .env
    
# Edit the .env file and set the following database configuration to match your database:

    DB_DATABASE=your_database_name
    DB_USERNAME=your_database_username
    DB_PASSWORD=your_database_password

# Then run:
    
    $ chmod -R 775 storage
    
    $ chmod -R 775 public/uploads
    
    $ chmod -R 775 bootstrap/cache
    
    $ composer install
    
    $ php artisan easybuy:install
    
# Backend Access:

    URL: http://your-domain/admin
    Username: admin
    Password: admin
