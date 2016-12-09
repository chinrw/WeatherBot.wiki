#Welcome to the WeatherBot wiki!

This program is to create a twitter bot which can provide people with weather information.

##Required Software

[Tweepy](https://github.com/tweepy/tweepy)

[Python 2.7](https://www.python.org/downloads/release/python-2712/)

##How to use?
- Get a twitter key and chat secret. Have a account on [twitter website](https://dev.twitter.com/) and create a application in  [twitter website](https://dev.twitter.com/)
- Get a account on [Weather Underground](https://www.wunderground.com/weather/api), and get a api key.
- create a key file with this format:   
Line 1:    'Twitter consumer key'  
Line 2:    'Twitter consumer secret'  
Line 3:    'Twitter access key'  
Line 4:    'Twitter access secret'  
Line 5:    'WUnderground API key'  

- Use [WeatherBot.py](https://github.com/chinrw/WeatherBot/blob/master/WeatherBot.py) file to get weather information update on your twitter bot timeline.  
####Format:  
python WeatherBot.py keyfiles every_update_interval

- Use [new_followers.py](https://github.com/chinrw/WeatherBot/blob/master/new_followers.py) to give new followers welcome and instruction message
####Format:  
python new_followers.py keyfiles 

- Use [streaming.py](https://github.com/chinrw/WeatherBot/blob/master/streaming.py) to provide interaction in direct message. 
####Format:
python streaming.py keyfiles
