# Large files (split)

GitHub giới hạn 100MB/file nên 2 file dưới được cắt thành các phần 90MB.

Ghép lại (Git Bash / Linux / macOS):

```
cat MSA38DN_Group2_CleanedData.xlsx.part* > ../MSA38DN_Group2_CleanedData.xlsx
cat MSA38DN_Group2_DemoVideo.rar.part* > ../MSA38DN_Group2_DemoVideo.rar
```

Windows (cmd):

```
copy /b MSA38DN_Group2_CleanedData.xlsx.part00+MSA38DN_Group2_CleanedData.xlsx.part01 ..\MSA38DN_Group2_CleanedData.xlsx
copy /b MSA38DN_Group2_DemoVideo.rar.part00+MSA38DN_Group2_DemoVideo.rar.part01+MSA38DN_Group2_DemoVideo.rar.part02+MSA38DN_Group2_DemoVideo.rar.part03+MSA38DN_Group2_DemoVideo.rar.part04 ..\MSA38DN_Group2_DemoVideo.rar
```
