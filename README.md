# Countdown
A word game solver bearing no resemblance to the show on Channel 4 whatsoever.

# Getting started
Requires Node.js 26 or later.

```
npm install    # Get dependencies
npm run build  # JS and CSS optimisations
npm start      # Run on port 3000
```

# Basic usage
## Command line
If you type `node countdown.js`, you get a recurring prompt. Input your anagram, and in true Susie Dent style it will give you the best words.

e.g.
```
> node countdown.js
  ready
  type input to solve (EXIT to exit)
> EMNRITFOS
  [ 'FERMIONS', 'SETIFORM', 'ENSIFORM' ]
  another? type EXIT to exit
> EAUPTDMAD
  [ 'ADAPTED', 'UPDATED' ]
  another? type EXIT to exit
> SODIGESOW
  [ 'GOODIES', 'WOODIES', 'ISODOSE' ]
```

## Web interface
Run the web server using `npm start`. You can then go to [localhost:3000](http://localhost:3000).

By default, this app will run on port 3000, but you can change it by setting the `PORT` environment variable. e.g. `PORT=3001 npm start`

This is the same interface that's live at [countdown.danielthepope.co.uk](https://countdown.danielthepope.co.uk). Hitting that site will generate an anagram for you, or you can add the anagram of your choosing to the URL (e.g. [/tnetennba](https://countdown.danielthepope.co.uk/tnetennba)) and it will generate the results for you.

![tnetennba](resources/readme/tnetennba.png)

# Word list
I am using the [Aspell](http://wordlist.aspell.net/dicts/) word list.
```
Custom wordlist generated from https://app.aspell.net/create using
the English Speller Database (ESDB) with parameters:
  Size: 70 (large)
  Spelling: GB
  Variant Level: 1 *default*
  Special: <none>
  Diacritics: strip

https://wordlist.aspell.net

ESDB Git Revision: Thu Dec 3 19:08:18 2026 -0500 [92f7c7b]
App Git Revision: Sun Dec 6 21:44:43 2026 -0500 [cb27e14]

Copyright 2000-2026 by Kevin Atkinson

Permission to use, copy, modify, distribute, and sell any part of the English
Speller Database (ESDB, previously known as SCOWLv2), or word lists
created from it, is hereby granted without fee, provided that the above
copyright notice appears in all copies and that both the above copyright
notice and this notice appear in supporting documentation.  Kevin Atkinson
makes no representations about the suitability of this database for any
purpose.  It is provided "as is" without express or implied warranty.

ESDB is derived from many sources, most of which are in the Public Domain.
Data from the Corpus of Contemporary American English (COCA) was also used.

All data from COCA comes from 3-gram data that is not freely available;
however, the usage is within the rights given by the NDA that was signed when
purchasing the data.  Data from COCA is also used in such a way that a
separate COCA license is not required as long as this notice is preserved.
More information on COCA is available at https://www.english-corpora.org/.

The primary source of words for ESDB comes from 12dicts and ENABLE2K.  Both
are in the Public Domain, but Alan Beale <biljir@pobox.com> deserves special
credit as he is the author of 12dicts and a major contributor to ENABLE2K.  In
addition, he gave me an incredible amount of feedback and created a number of
special lists in order to help improve the overall quality of ESDB.
```

I've previously used the [Moby word list](http://icon.shef.ac.uk/Moby/mwords.html).

# API
As well as a web interface, Countdown serves its own API. It's available through [RapidAPI](https://rapidapi.com/danielthepope/api/countdown).
