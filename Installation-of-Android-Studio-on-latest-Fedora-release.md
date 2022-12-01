## Step 01 - install dependencies
```
sudo dnf install -y java-11-openjdk-devel
```
## Step 02 - Download the latest version of Android Studio as tar.gz file
Please use the following link to download the tar.gz file from [https://developer.android.com/studio](https://developer.android.com/studio).
The file downloaded will be something like this `android-studio-2021.3.1.17-linux.tar.gz`
<br>OR<br>
Some thing similar to the above download method can be done via commandline:
```
wget https://dl.google.com/android/repository/commandlinetools-linux-9123335_latest.zip
```
## Step 03 - Extract the downloaded tar.gz file
```
tar -xvzf android-studio-*-linux.tar.gz
```
## Step 04 - Install Android Studio using installation shell script inside bin folder
```
sudo ./android-studio/bin/studio.sh
```
Now you will be able complete the installation


---

## Starting Android Studio from commandline
```
android-studio
```


