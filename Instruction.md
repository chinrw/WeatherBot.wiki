#Welcome to the WeatherBot wiki!

This program is to create a twitter bot which can provide people with weather information.

##Required Software

[Python 2.7](https://www.python.org/downloads/release/python-2712/)

[Tweepy](https://github.com/tweepy/tweepy)

[Weather Underground API](https://www.wunderground.com/weather/api)

##Installation
- Clone the repository
`git clone https://github.com/chinrw/WeatherBot.git`

##How to use?
- Get a twitter key and chat secret. Create an account on [Twitter](https://twitter.com/signup) and create an application on Twitter's [development page](https://dev.twitter.com/)
- Get an account on [Weather Underground](https://www.wunderground.com/weather/api), and get an API key.
- Create a key file with this format:

Line 1:    'Twitter consumer key'    
Line 2:    'Twitter consumer secret'    
Line 3:    'Twitter access key'    
Line 4:    'Twitter access secret'    
Line 5:    'WUnderground API key'  

Example:  
    `qwMfl4wbOavWyASDF53l6udM`  
    `We1p54xz0Xq1KDKANlfewhi944l4HD3TsipctCYTzgOT56C2fQ`  
    `978982428182463968-wkuk8Xo8Ky6NTHpx5lX6BL8wsVCmynr`  
    `fi3lp22xTCB1kBLkNu9qQaDHsPuwCFxfoDGi2s4FEp45Lj`  
    `8bca6f7d18b739df`  



- Use [WeatherBot.py](https://github.com/chinrw/WeatherBot/blob/master/WeatherBot.py) file to get weather information update on your twitter bot timeline.  
####Format:   
`python WeatherBot.py keyfiles every_update_interval`  

- Use [new_followers.py](https://github.com/chinrw/WeatherBot/blob/master/new_followers.py) to give new followers welcome and instruction message
####Format:  
`python new_followers.py keyfiles`  

- Use [streaming.py](https://github.com/chinrw/WeatherBot/blob/master/streaming.py) to provide interaction in direct message.  
####Format:  
`python streaming.py keyfiles`  
