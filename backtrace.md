<h2><a href="./using_guayadeque">Using Guayadeque</a></h2>

<h2>Getting A Backtrace</h2>
If you need to get a backtrace you must compile guayadeque from svn, see the <a hef="./installing#InstallSVN">instructions above</a>, But once you have the code to be compiled you need to do
<pre>cd guayadeque
./buildd
sudo make install
gdb guayadeque
from gdb type run [enter]</pre>

This will compile guayadeque with debug information and will run it from console being debuged using the debuger gdb
Once you get the crash at some point you must get back to the console and type
<pre>bt</pre>
and this will show a few lines of code calls and numbers. This is the information you need to post on the discussion forums for support.
