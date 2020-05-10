### `RuntimeWarning: coroutine was never awaited`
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

#### Resources
* [Learning Asyncio](https://stackoverflow.com/questions/54441424/learning-asyncio-coroutine-was-never-awaited-warning-error)