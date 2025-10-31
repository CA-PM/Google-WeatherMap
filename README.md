# Network WeatherMap Powered by OpenAPI and Google Maps
An interactive Geo-Map showing devices plotted using Geo-coordinates with interface connections.
Requires Google API license!!!

![WeatherMap powered by OpenAPI and Google Maps](WeathermapGoogle.jpg)

#### Install and Configure
##### NetOps Portal:
1. Download Application ZIP file from the GitHub repository
2. Launch CAPC and access the Administration -> App Installer interface 
3. Select the file downloaded in step 1
   3a. If updating from a previous version of the App, please select the option to update existing apps
4. Add an App View to the CAPC Dashboard or context page
5. Select the CPU Utilization Distribution by hour and save the view & dashboard

##### Data Aggregator
1. Requires creating a custom attribute on devices.
2. And setting the value on devices to allow connections.

##### SsoConfig
1. Need to change the Performance Center remote value for Custom Headers to allow third party URLs in app view.
2. Use this new value:
   Content-Security-Policy: default-src 'self'; script-src 'self' 'unsafe-inline' 'unsafe-eval' https://maps.googleapis.com; connect-src 'self' https://maps.googleapis.com; img-src 'self' https://maps.googleapis.com https://maps.gstatic.com data:; style-src 'self' 'unsafe-inline'; base-uri 'self'; frame-ancestors 'self'; font-src 'self'; frame-src 'self' https://maps.googleapis.com|X-Content-Type-Options: nosniff|X-XSS-Protection: 1; mode=block|Referrer-Policy: strict-origin|Feature-Policy: 'none'|Strict-Transport-Security: max-age=31536000; includeSubDomains; preload |Access-Control-Allow-Origin 'self' https://maps.googleapis.com

===================================================================================

License (refer to license.txt in folder for 3rd party license details)

Copyright (c) 2016 CA Technologies
 
The MIT License

Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the "Software"), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:
 
The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.
 
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN
THE SOFTWARE.

===================================================================================

