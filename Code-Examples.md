# Welcome to the AbuseIP-Checker usage guide

### Use Single API To Check A List Of IPs
* python AbuseIPChecker.py -i "input.txt" -a "86frh80dd21b....66aayhe6a4" -o "outputfile.csv"

### Check IP Reports For Last 90 Days
* python AbuseIPChecker.py -i "input.txt" -a "86frh80dd21b....66aayhe6a4" -o "outputfile.csv" -d 90

### Check IP Reports Using Multiple API To Bypass 1000/day Limitation
* python AbuseIPChecker.py -i "input.txt" -l "apilist.txt" -o "outputfile.csv" -d 90

### Filter US And IR Country Codes To Prevent IP Check From These Countries
* python AbuseIPChecker.py -i "input.txt" -a "86frh80dd21b....66aayhe6a4" -o "outputfile.csv" -f "US,IR"