### Note to Self
I started this project to help me create playlists from songs mentioned in a draft of [Changing the World: Rock 'n' Roll Culture and Ideology](http://www.dntownsend.com/Site/Rock/1orig.htm) by David Townsend, which I came across in my deep dive into 60s music. I'd like to see this project blossom into a full-fledged app for creating playlists out of webpages across the internet. Until then, I want to guide every development step with three goals:
* **Usability**: provide value while demanding the least effort possible from the user.
* **Usefulness**: offer functionality that people need.
* **Educational**: learn about Python, packaging, maybe web crawling, etc.

This also means that I should avoid reinventing the wheel. I've found some Chrome extensions that offer similar functionality ([like this one](https://chrome.google.com/webstore/detail/playtheinternet/hnldgcnkcblfbpdjjciadigkjkhkkohk?hl=en)) -- I should dive more deeply into the internet before I commit to building something pointless.

---

### Idea Catch-All
#### Web Scraping and Data Collection
The component(s) in this project for parsing documents for songs could be its own package/project. For example, the component could be expanded to find adjectives used to describe albums, artists, and songs. This could be useful if an end user wants to explore music under the label "psychedlic rock". Instead of only returning song/album names, the document parser could also return info about the adjectives used to describe them.

#### Non-Music Specific
I might want something that finds me books and gives me summaries so I can see if I might be interested in reading them. It might be useful for keeping up with new releases, or for finding out what books are causing conversation in little pockets of the internet, or for finding books that are often mentioned alongside another book that I already know and like.

In that case, some of the code might be similar, perhaps even reusable. Thinking about it this way would be a good way to figure out how to design the various modules and designate responsibilities.