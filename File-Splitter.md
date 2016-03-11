File Splitter is a command line tool to split the specified file, by specifying the maximum file size.

### Setup
[Download the app](https://github.com/sakapon/Tools-2016/raw/master/Downloads/FileSplitter-1.0.0.zip).

### Usage
#### How to split a file
```
FileSplitter <source-file-path>
```

Or, drag and drop the source file on Explorer.

Sample:
```
FileSplitter C:\Temp\abc.iso
```

So, the files abc.iso.000, abc.iso.001, abc.iso.002, ... are generated.

#### How to join split files
Use copy command.
```
copy /b abc.iso.000 + abc.iso.001 + abc.iso.002 abc.iso
```

or
```
copy /b abc.iso.* abc.iso
```

### Settings
Parameters can be specified on FileSplitter.exe.config.

* **MaxSizeInMegabyte** The maximum size of split files, in MB. 1024 represents 1 GB.

```xml
    <applicationSettings>
        <FileSplitter.Properties.Settings>
            <setting name="MaxSizeInMegabyte" serializeAs="String">
                <value>1024</value>
            </setting>
        </FileSplitter.Properties.Settings>
    </applicationSettings>
```
