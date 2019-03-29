Welcome to the Location-based-Weather-App-Using-Swift 

Install pod 'SwiftyJSON'
        pod 'AlamoFire'
        pod 'SVGProgressHUD'

Import CoreLocation and add CLLocationManagerDelegate to ViewController
Create Weather API in http://www.openweathermap.org
Add the weather url and API in the project
Update info.plist by adding privacy-location when in use usage description & privacy-location usage description
Add the following XML code to info.plist:

<key>NSLocationUsageDescription</key>
	<string>We need your location to obtain your current weathe conditions</string>
    <key>NSAppTransportSecurity</key>
    <dict>
        <key>NSExceptionDomains</key>
        <dict>
            <key>openweathermap.org</key>
            <dict>
                <key>NSIncludesSubdomains</key>
                <true/>
                <key>NSTemporaryExceptionAllowsInsecureHTTPLoads</key>
                <true/>
            </dict>
        </dict>
    </dict>
