This is the complete FTPKey methods list:

```C#
using (FTPKey.Client client = new FTPKey.Client("127.0.0.1", 21, "username", "password", "remotefolder", FTPKey.ConnectionProtocol.Ftp, FTPKey.EncryptionType.None))
{
    // Upload file from local path
    client.UploadFile("E:\\test.txt", "test.txt", false);

    // Upload file from stream
    using (Stream localFileStream = File.Open("E:\\test.txt", FileMode.Open, FileAccess.Read))
    {
        client.UploadFile(localFileStream, "test.txt");
    }

    // Download file
    client.DownloadFile("test.txt", "E:\\TempFtpDownload\\Prova.txt", false);

    // Download file stream
    using (Stream localFileStream = File.Open("E:\\test.txt", FileMode.Open, FileAccess.Write))
    {
        client.DownloadFile("test.txt", localFileStream, false);
    }

    // Verify a file existence
    client.FileExists("test.txt");

    // Verify a folder existence
    client.FolderExists("TestFolder");

    // Delete file
    client.DeleteFile("test.txt");

    // Delete a list of files
    client.DeleteFiles("*.txt");

    // Delete folder
    client.DeleteFolder("TestFolder");

    // Delete folder recursively
    client.DeleteFolder("TestFolder", true);

    // Rename a file
    client.RenameFile("test.txt", "test_2.txt");

    // Get a folder's file list
    string[] files = client.GetFilesList("*.txt");
    string[] files = client.GetFilesList("*.*");
    string[] files = client.GetFilesList("test*.txt");

    // Download a list of files into a local folder
    client.DownloadFiles("*.txt", "E:\\TempFtpDownload", false);

    // Set current folder
    client.SetCurrentFolder("TempFolder");
    client.SetCurrentFolder(@"\TempFolder");
    client.SetCurrentFolder(@".\TempFolder");
    client.SetCurrentFolder(@"TempFolder\SubTempFolder");

    // Set a different current folder (use "..\" sintax to move backward through the folder tree)
    client.SetCurrentFolder(@"..\TempFolder2");

    // Create a new folder
    client.CreateFolder("NewFolder");
    client.CreateFolder(@"\NewFolder");
    client.CreateFolder(@".\NewFolder");

    // Create a new folder tree (by default it creates all the missing folders and subfolders)
    client.CreateFolder(@"NewFolder\NewSubFolder");
}
```