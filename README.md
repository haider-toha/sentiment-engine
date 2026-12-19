# Sentiment Engine

An interactive globe that tracks how countries are covered in the news and on social media. Each dot represents a country. Its colour tells you how positive or negative the coverage has been.

Click a country to see how many articles went into its score. The same shade of red might come from five articles or five hundred.

A language model scores each article or post. Every hour, the Python backend groups those scores by country and takes a weighted average. An article from a news feed carries more weight than a post on Reddit or Mastodon.

MIT License
