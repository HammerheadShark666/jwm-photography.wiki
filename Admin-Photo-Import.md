### Overview

The photo import page allows admin users to import photos onto the site via a file upload dialog.  

<img src="https://github.com/HammerheadShark666/jwm-photography/assets/103519731/52ffc8a0-8915-45b2-9011-fa5277daa50e" width="70%">  

Once the import is completed, photos are shown on the Imported Photos tab.  Part of the import process involves extracting the EXIF data from 
the photos and storing it in the database.  The EXIF data can be seen in the imported photos table.  The table allows the user to enter additional 
data for the photo. 

<img src="https://github.com/HammerheadShark666/jwm-photography/assets/103519731/c1c78d65-628c-4097-b8f9-539afd939781" width="70%">  

If a photo already exists in the database with the same filename, then it won't be imported. Photos that failed to be imported are shown on 
the Failed to Import tab.
 
<img src="https://github.com/HammerheadShark666/jwm-photography/assets/103519731/f9bd22e2-9351-408f-9458-e57b37d32cc5" width="70%">  
