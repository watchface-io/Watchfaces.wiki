* [What are the different status messages?](#what-are-the-different-status-messages)
* [Why do I need to enter a key when I didn't need it before?](#why-do-i-need-to-enter-a-key-when-i-didnt-need-it-before)
* [How much requests does this app make per day? Do I go over my quota?](#how-much-requests-does-this-app-make-per-day-do-i-go-over-my-quota)
* [How to get an API key for Open Weather Map?](#how-to-get-an-api-key-for-open-weather-map)


## What are the different status messages?
* OWM wait: A new call to OWM is requested, wait 5 minutes or the amount that is set as OWM update time for something to get back.
* ERR: KEY: Invalid key, you need a key for One Call API 3.0. A regular key doesn't work.
* ERR: V3KEY: A v3.0 key is needed for this field. The entered key is empty or for v1.
* ERR: QUOTA: Day quota exceeded for the entered key (see quota)
* ERR: GPS: Location is invalid, see GPS err
* GPS err/ gps?: No gps location found, start an activity with GPS to fix this
* ERR: 400: I did something wrong in the implementation, you should never see this, if you do, please let me know
* ERR: 401: API Key invalid, see ERR: KEY
* ERR: 404: GPS invalid position
* ERR: 429: API Key quota exceeded
* ERR: -104: No phone connection
* ERR: -1000: Storage full
* More error [codes can be found here](https://developer.garmin.com/connect-iq/api-docs/Toybox/Communications.html)

## Why do I need to enter a key when I didn't need it before?
Last update introduces some changes to how API keys are handled. Previously, my personal key was used by default, which was feasible due to the low cost. However, the API has transitioned to the one-call 3.0 model, resulting in significantly higher costs.  Therefore, using a dedicated key is now necessary.  Don't worry though! A free API key provides ample usage for regular weather updates throughout the day.

## How much requests does this app make per day? Do I go over my quota?
If the update time is set to 5 minutes, it will call the API a maximum of 288 times per day, which is well below the 1000 calls quota for the free tier. 

# How to get an API key for Open Weather Map?
To use Open Weather Map (OWM), a ONE-CALL 3.0 API key is needed. 

To get your key, go to: 

[https://openweathermap.org/api](https://openweathermap.org/api). 

<img width="653" alt="" src="https://github.com/user-attachments/assets/52325f48-cb2e-4130-b5a5-5067cabb151c" />

Create an account using the subscribe button, and when logged in. Click on "My API Keys".

<img width="485" alt="" src="https://github.com/user-attachments/assets/36167e50-64a0-4fdc-b178-e5dfe92ddcea" />

Generate a key, and then copy the key to your clipboard.

<img width="309" alt="" src="https://github.com/user-attachments/assets/8ea287b8-f002-48ab-b3c1-a91764b32ed5" />

Open the watch-face settings, and paste the key into the "Open Weather MAP API key (OWM Key)" field:

<img width="670" alt="" src="https://github.com/user-attachments/assets/767feb1a-1ae8-43d4-b5ac-77adafd049aa" />


Press "Save" an you're all set. 


Note: You might notice a short delay (up to a few minutes) for weather data to appear. This is due to a limitation in the Garmin software, which allows only one internet request every 5 minutes. Keys may also take up to two hours to activate.