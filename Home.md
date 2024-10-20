Welcome to the tika_docker wiki!

THis repository houses the code to build a app which when given a folderpath, will fetch that document, extract the text and some other metadata in the file`s header. After extracting the data, It returns the data to the user.

There are benefits to this software being developed. Now if developers want a docker file/implementation project that will extract text from a document, they can use my package.

Right now this is a simply a script, but it will become an API or a reader of celery tasks so it can sit on any development setup and have little to no startup time to develop other features.

The backend code is written in python. I am aware about python not being a great fit for multi-threaded document processing, but one of the easiest programming languages to write, read and understand. However, there is a plan to make a rust version of this.
The front end is written in HTMX and its an SPA.





