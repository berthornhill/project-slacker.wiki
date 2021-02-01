# Technologies & Technical Challenges

## Backend: Node, express, mongoDB, AWS
- Memes templates will need to be stored long term, so we will incorporate AWS for storage. Users will be able to pull well known meme templates as well as user generated meme templates for use; paths to image files will be stored in our MongoDB.
- We will incorporate outside libraries to help with meme-ification and saving images; one such library will be npm's meme-creator.
- Our memes will have "tags" that group them into categories. User specific, theme specific, cohort specific, etc.

## Frontend: React/Redux/CSS
-Our frontend will utilize React to fetch data from AWS, create content, and store it in our backend. To that end, our user interface will include features mentioned above, of meme creation and template creation. Upon login, users will have their dashboard rendered, which will include their feed, meme creation, and template creation.