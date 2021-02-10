Table of Contents
=================

   * [General](#general)
      * [Writing metadata to files](#writing-metadata-to-files)

# General

## Writing metadata to files

`for /R "C:/FlutterDart" %%i in (*.mp4) do (AtomicParsley "%%i" --title "%%~ni" --overWrite)`

Reminder: Change ".mp4" to your file extensions!

Explanation: 

- /R = recursive search (search within all sub-directories)
- %%i = for loop variable
- %%~ni = keep only the filename