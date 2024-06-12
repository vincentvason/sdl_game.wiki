# File Directory
In the older version, must use built-in [FolderBrowserDialog](http://msdn.microsoft.com/en-us/library/system.windows.forms.folderbrowserdialog.aspx) class from Windows Form Application (WFA).
```
using (var dialog = new System.Windows.Forms.FolderBrowserDialog())
{
    System.Windows.Forms.DialogResult result = dialog.ShowDialog();
}
```
However, in the latest .NET. WPF have native [OpenFolderDialog](https://learn.microsoft.com/en-us/dotnet/api/microsoft.win32.openfolderdialog?view=windowsdesktop-8.0) class similar to OpenFileDialog.
```
var folderDialog = new OpenFolderDialog
{
    // Set options here
};

if (folderDialog.ShowDialog() == true)
{
    var folderName = folderDialog.FolderName;
    // Do something with the result
}
```

This new feature is included in Open Folder's Button in File Editor
```
 public void SelectFolderOnClick(object sender, RoutedEventArgs e)
 {
            OpenFolderDialog dialog = new OpenFolderDialog()
            {
                Title = "Please select 'stage' folder in WitchInTheWoods project."
            };

            if (dialog.ShowDialog() == true)
            {
                folderDirectory = dialog.FolderName;
                SelectFolderDisplay.Text = folderDirectory;
            };
 }
```
