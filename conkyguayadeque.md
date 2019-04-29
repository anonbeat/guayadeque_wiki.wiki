<h1>Conky</h1>
<p><img src="http://www.abload.de/img/conkyguayadequew4kgg.png" alt="conkyguayadeque"></p>

<p>People using conky can install a plugin called <a href="https://code.launchpad.net/~conky-companions/+junk/conkyguayadeque"><b>conkyguayadeque</b></a>.
There is also a thread at <a href="http://ubuntuforums.org/showthread.php?p=9668167">ubuntu-forums</a>.</p>

<p><br>In <b>Ubuntu</b> you first have to add the repository via:
<pre>sudo add-apt-repository ppa:conky-companions/ppa</pre>
and install it...
<pre>sudo apt-get update && sudo apt-get install conkyguayadeque</pre>
<br><b>ArchLinux</b> users can get it from <a href="https://aur.archlinux.org/packages.php?ID=39337">AUR</a> directly or via yaourt:
<pre>yaourt -S conkyguayadeque</pre>
<br><b>Gentoo</b> users can install it from sunrise-overlay.
If you haven't already added sunrise-overlay you can do it with layman
<pre>layman -a sunrise</pre>
First we have to unmask conkyguayadeque, because all packages in sunrise are masked 'untested'
<pre>echo "app-admin/conkyguayadeque **" >> /etc/portage/package.accept_keywords</pre>
Then install via
<pre>emerge -av conkyguayadeque</pre></p>

<br>There are two ways we can implement this plugin in our conky process: we can use a template file which defines the functions to be shown or we simply call all functions directly in our conkyrc. An example for the template file can be found in <br><b>/usr/share/conkyguayadeque/example/conkyGuayadeque.template</b> and can look like this:
<pre>${color1}Artist: ${color}[--datatype=AR]
${color1}Album: ${color}[--datatype=AL]
${color1}Title: ${color}[--datatype=TI]
${color1}Position: ${color}[--datatype=PT]/[--datatype=LE] - [--datatype=PP]%
${color1}Rating: ${color}[--datatype=RT]
${color1}Volume: ${color}[--datatype=VO]
</pre>
I have created my own template in /home/user/.conkyGuayadeque.template and have added this line to my conkyrc:
<pre>${execp conkyGuayadeque --template=~/.conkyGuayadeque.template}</pre>
A direct call of functions would look similar to this:
<pre>${color1}Album: ${color}${exec conkyGuayadeque --datatype=AL}
${color1}Title: ${color}${exec conkyGuayadeque --datatype=TI}
${color1}Position: ${color}${exec conkyGuayadeque --datatype=PT}/${exec conkyGuayadeque --datatype=LE}</pre>
Possible values for datatypes are (in bold):
status: <b>ST</b>
coverart: <b>CA</b>
title: <b>TI</b>
album: <b>AL</b>
artist: <b>AR</b>
genre: <b>GE</b>
year: <b>YR</b>
track number: <b>TN</b>
file name: <b>FN</b>
bitrate: <b>BR</b>
length: <b>LE</b>
current position in percent: <b>PP</b>
current position in time: <b>PT</b>
volume: <b>VO</b>
rating: <b>RT</b>
<br>Check the <b>README</b> and the example conkyrc in <br><b>/usr/share/conkyguayadeque/example/conkyrc</b> too.