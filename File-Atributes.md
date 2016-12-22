# File Atributes
By adding your attribute name into `$files` array in your respective model. The library will automatically try to process the data as a file.

Here's a couple operation that you can set for the files.

## Images
    $files = ["avatar"];

Add the following form input in order to do operation to the uploaded images.
### File Name
    "avatar" : "files.jpg" // results : avatar_name = generated md5 of the file.
    // To set the filename
    "avatar_name" : "test.png" // results : avatar_name = test.png
    // Library is clever enough to check if the name inputted have any extension or not, if there's no extension on the attribute name, it will grab the extension from the file and automatically append to the name
    "avatar_name" : "test" // results : avatar_name = test.png
    // It also checking if the extension in the name is a proper extension for the file, giving a confidence that the file wont be saved with wrong extension
    "avatar_name" : "test.pdf" // results : avatar_name = test.png