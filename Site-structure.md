# Content
### Folder structure
- Folders organized by Language -> Grade -> Title
- Title folder contains:
    - Video
    - Captions
    - Images
    - Transcription
    - Subtitles
- When a new folder is added, run a script to update the pre-defined HTML pages, so that these don't need to be recreated for each request
- The content delivery page will simply seek its content from a given folder, and then follow hard-coded relative paths to the content

### Site structure
- Home page, with site description in multiple languages
- Contents page for each language
- Search page: language, level, topic, key words, surprise me (based on profile)
- Content delivery page: video, transcription, help column

# Database
A Neo4j graph database, to track the relationships between words and users, and how the interact. 

### Words
The Words section of the database is shared with the [Graded Writing](https://github.com/lexogram/graded-writing) project.

### [Users](https://github.com/lexogram/vo/wiki/Database---users)

### Notes

