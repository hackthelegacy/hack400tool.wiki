# Usage of the _hack400auditor_ tool
![](https://github.com/hackthelegacy/hack400tool/blob/master/docs/hack400auditor.png)

## How to run?
You can find hack400auditor in the [dist](https://github.com/hackthelegacy/hack400tool/tree/master/dist/hack400auditor) folder.

Either double-click on it or run it from command line using `java -jar hack400auditor.jar`. The advantage of running the tool from command line is that you will see any possible (debug) error messages.

## GUI

The main window of hack400 looks as follows:

![](https://github.com/hackthelegacy/hack400tool/blob/master/docs/hack400auditorGUI.png)

In order to perform a scan, enter the _system DNS name_ (or IP address), _user name_ and _password_ into designated fields and press the _Scan_ button. 

If you wish to connect using secure ports, make sure that the _Use SSL_ option is checked.

During the scan, you can follow the progress in the status log field. After the scan is finished, the generated PDF file will be shown automatically on screen. Should you have no default PDF viewers installed, the file will be available in the `output` folder.

### ❗️ ❗️ ❗️ **NOTE FOR SSL USE** ❗️ ❗️ ❗️ 
**_This program was written and compiled in compatibility mode for JDK1.7 and is designed to automatically accept self signed certificates. However, your specific Java version or settings in `java.security` may restrict that as well as restrict the usage of e.g. weak encryption algorithms, leading to SSL handshake errors. Please consult Java documentation for your specific situation, should any SSL related errors occur. You may also wish to add your trusted certificates using `<JAVA HOME>\bin\keytool -importcert -v -trustcacerts -file <certificate .cer file> -keystore <certificate store, usually cacerts>`._**