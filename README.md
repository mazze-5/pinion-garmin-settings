# Garmin App for Pinion Smart.Shift Settings

This is a ConnectIQ widget for changing the settings on a Pinion Smart.Shift Gearbox.

![Connecting](https://timang.us/assets/bikes/pinion-garmin-app-3.png) ![Main Menu](https://timang.us/assets/bikes/pinion-garmin-app-5.png)

Read more about it on my blog [here](https://timang.us/2025-08-09-pinion-garmin-settings/).


Some Hints
* If you need to build this on your on you need a secrect developer-key for signing
  ```
  openssl genrsa -out developer_key.pem 4096
  openssl pkcs8 -topk8 -inform PEM -outform DER -in developer_key.pem -out developer_key.der -nocrypt
  base64 -i developer_key.der // Copy output to GitHub Repo Settings -> Secret Action-Variable 'DEVELOPER_KEY'
  ```
* CI pipelne runs on push or for example if you create a new branch
* Download artifact, extract and copy prg-File to you garmin device under `/garmin/Apps`
  * My garmin device does not connect as mass storage, so I have used [openmtp](https://github.com/ganeshrvel/openmtp/releases) to do this
  
