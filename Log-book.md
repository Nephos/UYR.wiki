# Step 1 - Update/Analysis of the project

- __(3 hours, 2 people) 24/01/2017__: Update opencv. The project uses the old api. Modules, functions and functions changes are done. The work required to understand the dependencies (not documented) and to basically understand the api of opencv. The steganography stuff seems to be integrated inside the project (no external dep).

- __(3 hours, 2 people) 25/01/2017__: Install python-twitter. Twitter does compress the uploaded files, so the bits are lost. Uploading 2 little files (4,9KB) does not modify the new file in some cases. After more tests, twitter always modifies the file uploaded, so the plateform is not usable. The initial project (A Novel Approach Covert Channel for Secret Communications) is challenged because most of the common platform of media-sharing are using such models (recompression - re-encoding).

- __(1 hour, 1 people) 26/01/2017__: Check if the downloaded video from youtube are identical for each client. ``youtube-dl`` tools cannot confirm this hypothesis. Further investigations are required (plugins, ...)

<!-- # Step 2 - Analyse the steganography action


# Step 3 - Attack the project

- pattern of twitter publication

# Step 4 - Upgrade the project

-->