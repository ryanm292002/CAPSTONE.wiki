Reflections as I work on this project:

- Virus total first api that is being setup, lots of online documentation of setting this api up, seems to be pretty common
- Not terribly hard to setup the code, first day code worked but results are not accurate, no matter what URL I put into the code -
  - it gives the same results of the malicious verdict aswell as the same scan date, scan date will most likely be used because if something
  - has not been scanned on virus total for example since 2022 then the results may not be accurate. Does api rescan url?
  - fine tuning on the code and further reading VT api documentation I got it to work, currently I have inside the code a manual setup that you have to code what url is scanned on VT but it does give results, I tested clean URLS and malicious URL by going to VT and scanning then running my tool. 
