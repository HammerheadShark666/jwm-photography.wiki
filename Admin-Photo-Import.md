
### Overview

The photo import page allows admin users to import photos onto the site via a file upload dialog. 
 
![Admin-Import-2](https://github.com/HammerheadShark666/jwm-photography/assets/103519731/52ffc8a0-8915-45b2-9011-fa5277daa50e)

Once the import is completed, photos are shown on the Imported Photos tab.  Part of the import process involves extracting the EXIF data from 
the photos and storing it in the database.  The EXIF data can be seen in the imported photos table.  The table allows the user to enter additional 
data for the photo.

![Admin-Imported-Successful-3](https://github.com/HammerheadShark666/jwm-photography/assets/103519731/c1c78d65-628c-4097-b8f9-539afd939781)

If a photo with already exists in the database with the same name, then it won't be imported. Photos that failed to be imported are shown on 
the Failed to Import tab.

![Admin-Imported-Failed-2](https://github.com/HammerheadShark666/jwm-photography/assets/103519731/f9bd22e2-9351-408f-9458-e57b37d32cc5)

