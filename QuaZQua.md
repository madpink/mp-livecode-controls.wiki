QZQ (pronounced "quazqua") is a quick "markup" system that was started and used at university on an old VAX/VMS system. I got into the habit of using it, and tend to keep using it in many of my program and scripts.

The letters "Q" and "Z" are almost never together, so it was a safe combination to use. It's main purpose in programming and scripts was to setup bookmarks or placeholders to quickly search on (this was all terminal based and we didn't have a Unix system yet). It's usage as I show below was for entering characters that were harder to work with such as returns and tabs. The original QZQ had codes for all characters that required hitting the shift key.

Text and labels that are displayed can use the following qzq codes for formatting.
* qzqc = comma (,)
* qzqs = space
* qzqq = double quotes (")
* qzqt = tab
* qzqv = sequence of quotes comma quotes  (",")
* qzqz = carriage return

Some examples:

1. set the controlText of widget "UberControl" to "Please pressqzqzthe button."

Would be displayed:

     Please press
     the button.

2. set the controlText of widget "UberControl" to "qzqqOnionsqzqvGreen PeppersqzqvCeleryqzqq"

Would be displayed:

     "Onions","Green Peppers","Celery"

3. set the controlText of widget "UberControl" to "qzqqHell is other people.qzqqqzqzqzqtJean-Paul Sartre, No Exit"

Would be displayed:

    "Hell is other people."
         -Jean-Paul Sartre, No Exit

4. set the controlText of widget "UberControl" to "qzqqGuestsqzqcqzqslikeqzqsfishqzqcqzqsbeginqzqstoqzqssmellqzqsafterqzqsthreeqzqsdays.qzqqqzqzqzqt-BenjaminqzqsFranklin"

Would be displayed:

     "Guests, like fish, being to smell after three days."
          -Benjamin Franklin

Irrelevant notes: originally we just pronounced it "Q-Z-Q" but I played World of Warcraft when it came out, and my character had a pet named "Quazqua," which is where I changed the pronunciation.  Silly fact, but there you go.
