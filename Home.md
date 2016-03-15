Welcome to the EcommercePlatform wiki!

This is an Ecommerce site built using the Slim Framework.

The online store is called 'Bookie Monster' and sells new books.

To run the app please 'run composer.phar install'

1.running slim server to view the project from within "BookieMonster" directory - please use "php -S 0.0.0.0:8080 -t public/ public/index.php" then navigate to http://0.0.0.0:8080/

Database:
create database named: 'bookie_monster';
change localDbConnection.php to your local settings (found in 'config' directory);
queries for creating tables and dummy data are in 'data' directory; 

Add Book: There is various validation html5/javascript and php on the fields to add a new book. when uploading image- please note a standardised size is expected (however we have made allowances to accomodate slightly different sizes responsively where possible). Please note image upload is not available on small devices and can also not be done via csv product upload (this is where the edit functionality is useful - allowing users to add images at a later date when using a laptop/desktop).

Upload by CSV:
csv upload is not available on mobile devices;
it is assumed that user knows appropriate category numbers and format number;
template csv file (including one example) can be found in data folder (also been shared with you on google drive);
first row contains columns names;
this only structure allowed, otherwise upload will not work; csv files uploads are saved in data/uploadedCsv folder for future reference;
please note: prices must be written as floats, even if it is a whole number;
please note: format, category, stock level, year published must be written as integers;

Manage featured: There is a maximum of 21 featured books. These display on the jquery slider on the homepage (plugin with a little bit of tinkering). If you search with nothing in the search bar you will get all the results, alternatively you can search a particular item if you know what you are looking for.

6.Adding books to basket: Please note you can only add items to the basket depending on there stock level - eg: 3 left in stock means a request to add 4 will fail validation and you will be notified. Alot of the items in the dummy database only have a stock level of 1 so please be careful of this!

Backoffice login:

to login to backoffice please go to: http://0.0.0.0:8080/adminDashboard username: "Mike" and password is "admin".
