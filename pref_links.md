<h2><a href="./preferences">Guayadeque Preferences</a></h2>

<h3>Links</h3>
<img src="http://guayadeque.org/uploads/manual/image39.png" height="381" width="596"  alt="Guayadeque Preferences Links>

<p>This is one of the most interesting features this program has. It allow to search online for information about artists, albums or tracks. You can specify any links you want. Take in mind that the <b>{lang}</b> is replaced by the language you have configured in Online Preferences and the <b>{text}</b> is replaced with the info you are looking for, an artist, album, track, etc.</p>

<p>You can sort the links in the way you want them to appear in the contextual menu.</p>

<p>For example in the Last.fm panel you can select the suggest artists or albums and ask for them in Wikipedia, Google, or any other link you have added... Select yourself the options.</p>

<p>For example you can add to the default links the next ones:</p>

<pre><b>ThePirateBay</b>
http://thepiratebay.org/s/?q={text}&all=on&page=0&orderby=3</pre>

<pre><b>MiniNova</b>
http://www.mininova.org/search/?search={text}</pre>

<pre><b>Demonoid</b>
http://www.demonoid.com/files/?category=2&subcategory=All&quality=All&seeded=0&external=2&query={text}&uid=0&sort=</pre>

<pre><b>AvaxHome</b>
http://avaxsearch.com/avaxhome_search?q={text}&a=&c=2&l=&sort_by=date_desc&commit=Search</pre>

<h3>How to add your own links</a></h3>

If you want to know how to include your own search engines here is how. As an example we'll use 7digital

1-Go to <a href="http://www.7digital.com/">http://www.7digital.com/</a>
2-Make a search, for example <b>the ramones</b>. Look at the address bar. This is what you get:

http://www.7digital.com/Search?search=<b>the+ramones</b>&searchtype=global&submit=Search

3-See your actual search highlithed. Substitute this for {text} so you have:

http://www.7digital.com/Search?search=<b>{text}</b>&searchtype=global&submit=Search

4-Copy and paste this as another Link in Preferences and call it <b>7digital</b>
5-Done!!

<br>
<h3><a href="./pref_commands">Commands</a></h3>
