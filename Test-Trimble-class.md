# Prerequisites
Download to the local web server the actual Trimble almanac from ftp://ftp.trimble.com/pub/eph/almanac.alm
See issue #1, why you have to do this.

# Usage
1. Clone or copy project root directory under your web server document root
2. Update the location and name of almanac file in almanac_test.html at line #10
2. Open localhost/SatElite/test/almanac_test.html
3. You'll get a list of all satellite geocentric positions at the current time
4. Use independent method to calculate and check positions

Don't forget weekly update the almanac file!