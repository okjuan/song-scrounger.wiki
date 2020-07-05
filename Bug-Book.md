## Song Scrounger Package V0.1.x
### Test Case [Rock 'n' Roll Deep Cuts](https://www.cleveland.com/life-and-culture/erry-2018/10/e019f375311818/rock-roll-hall-of-fame-deep-cu.html)
July 5 2020
#### All causes of confusion
- quoted non-song: e.g. album, non-music entity
- matching artist only named in different contexts
- (IMPORTANT) “Miami 2017 (See the Lights Go Out on Broadway)”
- (IMPORTANT) November Rain by Guns ’N Roses not detected
- (IMPORTANT) song “Jesus” missed altogether
- (IMPORTANT) accent on song title (Hit by Varese)
- (IMPORTANT) “D.O.A.” by Van Halen confused because of last period
- (IMPORTANT) “Moonage Daydream” by Eagles of Death Metal should not be matched
- (IMPORTANT) “Born Under Punches (The Heart Goes On)” not matched
- (IMPORTANT) “The Rain Song” by Andre Chaves should not have been matched
- (IMPORTANT) “Running to Stand Still” by Andi Starr should not have been matched
- (IMPORTANT) “Here, There and Everywhere” by George Shearing shouldn’t have matched
- (IMPORTANT) “’Til I Die” by Beach Boys not found!!
- (IMPORTANT) Weird quote marks not recognized
- (IMPORTANT) “Bad” not found to be by U2
- two version of Tom Petty song, with slightly different artist names
- song named twice, but only once with its artist => 1+ versions included with false artist match
    - (e.g. artist named “First” detected as possible author of song “Isolation”)
- B-Boy Bouillabaise
- Typos in article
  - Working instead of Workin’
- two version exist… maybe one is explicit? idk (Stevie Wonder The Songs of Key Life” 

Mitigation Ideas
- Look for matching albums before reducing by popularity
- Support a “strict” mode of sorts for cases when the text explicitly lists songs with their artists on the same line. (e.g. https://www.cleveland.com/life-and-culture/erry-2018/10/e019f375311818/rock-roll-hall-of-fame-deep-cu.html)

---

### Test Case [History of Rock 'n' Roll Ch 4](http://www.dntownsend.com/Site/Rock/4unrest.htm)
Problems observed from testing on [this webpage](http://www.dntownsend.com/Site/Rock/4unrest.htm) as the input file:
Extraneous info in song name
- only one Rolling Stones song found...
    - one cause: things like "Mono Version", "Stereo Version", "Live" in the song title
    - I assume it isn't because case sensitivity?
    - Led Zeppelin didn't get picked up... perhaps because they appear as "Led Zeppelin's"?
        - I think it's probably just cuz of the "Mono Version" prob again   
    - failed to match Patrick Henry because his song has "Chapter x" in the name

Artist Token-Based Matching Too Lenient
- the song Well Dressed Man is included for both Village Green (incorrect) AND The Kinks (correct)
    - Village appears in one place and Green(wich) elsewhere
- the song Needles and Pins... by The Searchers (correct) and by Cher (incorrect)

- multiple matching versions of song with same artist!
- non-song in quotes e.g. "pirate", "Heartbreaker", "important", "successful", "Oh Yeah"


things to do
- takes.. kinda long? wonder how much it'd help to look only in current paragraph at first
- return more song data to use as discernment criteria e.g. popularity
- figure out why I got an empty result for a song name (no spotify URIs)

---

### `RuntimeWarning: coroutine was never awaited`
#### Breaking Changes
While using this [python client](https://pypi.org/project/spotify/).
```py3
    async with spotify.Client(self.client_id, self.secret_key) as cli:
        # Where spotify_client is the python client
        user = await spotify_client.User.from_user_token(cli, self.bearer_token)
```

#### Error Message
```
$ python test_song_scrounger.py
~/.virtualenvs/song_scrounger/lib/python3.7/site-packages/spotify/client.py:164: RuntimeWarning: coroutine 'WrappedUser.__await__' was never awaited
  return await User.from_token(self, token)
RuntimeWarning: Enable tracemalloc to get the object allocation traceback
/Users/juan/.virtualenvs/song_scrounger/lib/python3.7/site-packages/spotify/client.py:164: RuntimeWarning: coroutine 'User.from_token.<locals>.constructor' was never awaited
  return await User.from_token(self, token)
RuntimeWarning: Enable tracemalloc to get the object allocation traceback
TypeError: __await__() returned a coroutine
```

#### Workaround
I looked into the package code and replicated the logic I saw:
```py3
    async with spotify.Client(self.client_id, self.secret_key) as cli:
        http = spotify.http.HTTPUserClient(
            self.client_id, self.secret_key, self.bearer_token, None)
        data = await http.current_user()
        user = spotify.User(cli, data)
```

#### Resources
* [Learning Asyncio](https://stackoverflow.com/questions/54441424/learning-asyncio-coroutine-was-never-awaited-warning-error)