### Song Scrounger Package V0.1.x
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