# Azure Blob storage

Add the connection string to app.config or web.config 
```csharp
 <add key="StorageConnectionString" value="DefaultEndpointsProtocol=https;AccountName=account-name;AccountKey=account-key" />
```
### Our blob images URI
Original: https://techsupportfiles.blob.core.windows.net/images/original/

512*512: https://techsupportfiles.blob.core.windows.net/images/512/

64*64: https://techsupportfiles.blob.core.windows.net/images/64/

32*32: https://techsupportfiles.blob.core.windows.net/images/32/

## Upload Files
Add reference to TechSharedLibraries
```csharp
AzureBlobUploader.UploadImageAsync(string filePath)
AzureBlobUploader.UploadFileAsync(string filePath)
AzureBlobUploader.UploadFilesAsync(List<string> files)
```

## Download files
Use the URL(above)+FILENAME 
Under development
```csharp
// Retrieve storage account from connection string.
CloudStorageAccount storageAccount = CloudStorageAccount.Parse(
    CloudConfigurationManager.GetSetting("StorageConnectionString"));

// Create the blob client.
CloudBlobClient blobClient = storageAccount.CreateCloudBlobClient();

// Retrieve reference to a previously created container.
CloudBlobContainer container = blobClient.GetContainerReference("mycontainer");

// Retrieve reference to a blob named "myblob.txt"
CloudBlockBlob blockBlob2 = container.GetBlockBlobReference("myblob.txt");

string text;
using (var memoryStream = new MemoryStream())
{
    blockBlob2.DownloadToStream(memoryStream);
    text = System.Text.Encoding.UTF8.GetString(memoryStream.ToArray());
}
```