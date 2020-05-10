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