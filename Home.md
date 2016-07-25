Welcome to the operations wiki!

## Issue Templates

You can use Python to urlencode a multi-line text:

```python
>>> import urllib
>>> urllib.quote("""Hello
... 
... 
... 
... World""")
'Hello%0A%0A%0A%0AWorld'
>>> 
```

### Meeting - [Create Issue](https://github.com/gtalug/operations/issues/new?title=%3Cmonth%3E%20%3Cyear%3E%20Meeting&labels=Meetings&body=-%20%5B%20%5D%20Find%20a%20speaker%0A-%20%5B%20%5D%20Get%20talk%20description%20from%20speaker%0A-%20%5B%20%5D%20Update%20the%20website%0A-%20%5B%20%5D%20Send%20out%20the%20announce%20message%0A-%20%5B%20%5D%20Create%20Facebook%20and%20Google%2B%20events%0A-%20%5B%20%5D%20Schedule%20tweets%20in%20TweetDeck%20%28week%20before%2C%20day%20before%2C%20day%20of%29%0A-%20%5B%20%5D%20Send%20out%20the%20announce%20message%20week%20before%20meeting%0A-%20%5B%20%5D%20Start%20a%20discussion%20on%20the%20%3Ctalk%40gtalug.org%3E%20about%20where%20we%20are%20going%20to%20dinner%0A-%20%5B%20%5D%20Send%20out%20the%20announce%20message%20day%20before%20the%20meeting%0A-%20%5B%20%5D%20Email%20the%20speaker%20the%20day%20before%20the%20meeting%20to%20give%20contact%20information%20and%20ask%20if%20they%20have%20any%20requirements%0A-%20%5B%20%5D%20Get%20presentation%20resources%20%28i.e.%20presentation%20file%29%20from%20the%20speaker%0A-%20%5B%20%5D%20Create%20an%20issue%20for%20next%20month%27s%20meeting)

```
- [ ] Find a speaker
- [ ] Get talk description from speaker
- [ ] Update the website
- [ ] Send out the announce message
- [ ] Create Facebook and Google+ events
- [ ] Schedule tweets in TweetDeck (week before, day before, day of)
- [ ] Send out the announce message week before meeting
- [ ] Start a discussion on the <talk@gtalug.org> about where we are going to dinner
- [ ] Send out the announce message day before the meeting
- [ ] Email the speaker the day before the meeting to give contact information and ask if they have any requirements
- [ ] Get presentation resources (i.e. presentation file) from the speaker
- [ ] Create an issue for next month's meeting
```