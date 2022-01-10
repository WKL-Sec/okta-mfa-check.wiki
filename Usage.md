A few prerequisites are required to use the script to the fullest.

* Valid OKTA Accounts
* Python3
* OKTA URL Target
* Selenium Python
* ChromeDriver

There are two (2) options that are always required for the script to execute:
* ChromeDriver
* OKTA URL

### Example Usage

This will run script in single-mode. This targets a single username and password.
```
python okta-mfa-check.py -u username -p password -d ./chromedriver -x "https://example.okta.com"
```

This will run script in multi-mode. This targets a username file and password file. Each username in the file must match a line in password file. Examples have been uploaded.
```
python okta-mfa-check.py -P userfile -P passwordfile -d ./chromedriver -x "https://example.okta.com"
```

Set time delay option to 15 seconds with multi-mode to help increase success of script.
```
python okta-mfa-check.py -P userfile -P passwordfile -d ./chromedriver -x "https://example.okta.com" -t 15
```

Set proxy for Selenium with single-mode option
```
python okta-mfa-check.py -u username -p password -d ./chromedriver -x "https://example.okta.com" --proxy 11.456.448.110:8080
```

Set custom log file
```
python okta-mfa-check.py -u username -p password -d ./chromedriver -x "https://example.okta.com" -o stigscorp.log
```

Set custom username and password fields for OKTA login page. We also set submitfield to true which searchs for the "SignIn" buttom
```
python kent-okta-mfa-check.py -u bjones@stigscorp.com -p Winter2022 -d ./chromedriver -x "https://stigscorp.okta.com" --usernamefield input28 --passwordfield input36 --submitfield true -t 4
```

Example of Multi-Mode. Uses a username file and password file with custom username/password HTML inputs: 

![image](https://github.com/WKL-Sec/okta-mfa-check/blob/media/okta-mfa-check01.png)

Example of Single-Mode. Uses a single username and password with custom username/password HTML inputs: 

![image](https://github.com/WKL-Sec/okta-mfa-check/blob/media/okta-mfa-check02.png)

Help Message
```
optional arguments:
  -h, --help            show this help message and exit
  -U USERNAMEFILE, --usernamefile USERNAMEFILE
                        Text file containing list of usernames
  -P PASSWORDFILE, --passwordfile PASSWORDFILE
                        Text file containing list of passwords to match each line of usernames in file
  -u USERNAME, --username USERNAME
                        Username to test for MFA
  -p PASSWORD, --password PASSWORD
                        Password for Username to test MFA
  -d CHROMEDRIVERPATH, --chromedriverpath CHROMEDRIVERPATH
                        Chromedriver path to use with selenium
  -x URL, --url URL     OKTA URL to be tested against: https://stigs.okta.com
  -o [OUTFILE], --outfile [OUTFILE]
                        Outfile to Log file. Default log file set in current dir.
  -t [TIMEDELAY], --timedelay [TIMEDELAY]
                        Set time delay for OKTA /user/settings/account page to load. Default is 7 seconds
  --proxy PROXY         Set proxy server for selenium. Ex: 11.456.448.110:8080
  --usernamefield USERNAMEFIELD
                        Set username ID HTML field for Selenium. Only use if target OKTA page is not using ID: okta-signin-username
  --passwordfield PASSWORDFIELD
                        Set password ID HTML field for Selenium. Only use if target OKTA page is not using ID: okta-signin-password
  --submitfield SUBMITFIELD
                        Set Selenium to find the submit field by searching for 'Sign In' value. Only use if target OKTA page is not using ID: okta-signin-submit
```
