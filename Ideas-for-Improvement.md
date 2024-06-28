1. Migrate the data from csv to a proper database. Some candidates would be postgres, mysql, mongodb etc.

2. Use a proper storage instead of the data folder for temporary files generated.
This could be dropbox, box, aws s3 etc.

3. Deploy it on external infrastructure. Examples:
AWS EC2, Heroku, Docker

4. Dockerize the application. 

5. Build a proper UI (React based). 

6. Build a proper backend for front end (BFF). This will expose APIs for the UI and will fetch data from the database. 

7. Introduce an event based mechanism for processing. For example, you fetch the latest house prices.
For every house price that has changed from the last price, you will have to generate an event and put it in a queue.
Then we have a subscriber that picks up the changed price and updates the database.
Technology: kafka


 
