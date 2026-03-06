# Docker_Tasks

CMD vs ENTRYPOINT

CMD sets the default command and can be easily overridden with docker run.

ENTRYPOINT defines the main command that always runs.

Arguments passed in docker run are appended to ENTRYPOINT.


COPY vs ADD

COPY only copies files from host → container.

ADD can also extract .tar files and download from URLs.

Best practice: use COPY unless you need ADD’s extra features. 
