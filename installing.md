<strong>
<h2>
  This section need to be updated completelly. Please read instructions in the discussions.
</h2>
</strong>

<ul>
  <li><a href="./manual">GUAYADEQUE MUSIC PLAYER</a></li>
  <li><a href="./manual#TableOfContent">Table of Contents</a></li>
  <li>Installing Guayadeque
    <ul>
      <li><a href="#InstallPPA">Installing from PPA</a></li>
      <li><a href="#InstallGIT">Installing from git</a></li>
      <li><a href="#InstallSRC">From Source Code</a></li>
      <li><s><a href="#InstallUBU">Installing from Ubuntu Repository</a></s></li>
      <li><a href="#InstallARCH">Installing in Arch Linux</a></li>
      <li><a href="#InstallGENTOO">Installing in Gentoo Linux</a></li>
      <li><a href="#InstallMAG">Installing in Mageia Linux</a></li>
      <li><a href="#InstallFEDORA">Installing in Fedora Linux</a></li>
    </ul></li>
  <li><a href="./preferences">Guayadeque Preferences</a></li>
  <li><a href="./using_guayadeque">Using Guayadeque</a></li>
</ul>

<a name="InstallGuayadeque"></a><h1>Installing Guayadeque</h1>
<p>You can install Guayadeque from different sources. You can install from a PPA (Personal Package Archives), from source code directly, from subversion repository or from your distribution package. We are going to cover only the ones we support :</p>

<a name="InstallPPA"></a><h3>Installing from PPA :</h3>
<p>
This is the easiest method to install Guayadeque as you only need to add the source of the repository and use your preferred package manager to add the program.
If you want to do it from the command line you just need to do</p>

<pre>sudo add-apt-repository ppa:anonbeat/guayadeque
sudo apt-get update
sudo apt-get install guayadeque</pre>

<s><p>Also notice in the ppa there are two versions: <strong>guayadeque</strong> and <strong>guayadeque-svn</strong>. The package <strong>guayadeque</strong> is only updated with stable releases and <strong>guayadeque-svn</strong> is updated more often but can be more unstable.</p></s>

<a name="InstallGIT"></a><h3>Installing from git :</h3>
<p>Why install from git? Because the git provides the most up to date version with the latest corrections and improvements made by the developer. This way you can help by testing and providing bug reports to the ongoing project. However, be aware that this is a bleeding-edge version that can sometimes introduce new bugs.</p>

<p>The first step we need to do is install the development tools we will use to build the executable. To do so, open a terminal and type
<pre>sudo apt-get install git build-essential cmake gettext</pre>
</p>
<p>Once this have been installed we need to install the development dependencies needed by Guayadeque.To install them you need to run

<pre>sudo apt-get install libwxgtk3.0-dev libtag1-dev libwxsqlite3-3.0-dev libsqlite3-dev
sudo apt-get install libcurl4-openssl-dev libdbus-1-dev libgstreamer1.0-dev libgstreamer-plugins-base1.0-dev libgpod-dev libindicate-dev</pre>
</p>

<p>Now we can grab the source code and start building the project. To do so run in the terminal:

<pre>cd
git clone https://github.com/anonbeat/guayadeque.git
cd guayadeque
./build
sudo make install</pre>
</p>
Note: If you want to build a debug version instead of run <strong>./build</strong> you need to run <strong>./buildd</strong>

<p>From time to time you may want to update the git code to the latest version in development. To do it you must do :

<pre>cd ~/guayadeque
git pull
./build
sudo make install</pre>
</p>
<p>If you want to know what changes have been done in the git repository you can do :

<pre>cd ~/guayadeque
git log</pre>
</p>
<a name="InstallSRC"></a><h3>From Source Code :</h3>
<p>The process to install it from source code is almost the same as the svn method, but you have to obtain the source code from the Guayadeque <a href="./Download">download page</a> and save it somewhere in your hard disk.</p>

<p>Once the file is on your hard disk you need to decompress the file. For that you can use

<pre>tar xfvz guayadeque-x.x.x.tar.gz</pre>

Note: Need to replace x.x.x with the correct version.
</p>
<p>Before you can build it you need to install the dependencies. To do so just run from your command line

<pre>sudo apt-get install build-essential cmake gettext
sudo apt-get install libwxgtk2.8-dev libtagc0-dev libsqlite3-dev libcurl4-openssl-dev libdbus-1-dev libgstreamer0.10-dev libflac-dev libgpod-dev libwxsqlite3-2.8-dev</pre>
</p>
<p>Now it is time to compile the code. To do it go to the directory where the source code was extracted and run

<pre>./build
sudo make install</pre>
</p>
<a name="InstallUBU"></a><h3>Installing from Ubuntu Repository :</h3>
<p>This is the easiest method as you only need to search for the guayadeque package and select install or if you prefer from console run</p>

<pre>sudo apt-get install guayadeque</pre>

<a name="InstallARCH"></a><h3>Installing in Arch Linux :</h3>
<p>Guayadeque is not currently in the official Arch repositories. You have to install it from the AUR by running the following from terminal:</p>

<pre>yaourt -S guayadeque</pre>
To install from SVN
<pre>yaourt -S guayadeque-svn</pre>
To remove Guayadeque run this in terminal
<pre>yaourt -R guayadeque</pre>
or
<pre>yaourt -R guayadeque-svn</pre>
<p>You can find Guayadeque in the AUR <a href="http://aur.archlinux.org/packages.php?K=guayadeque">here</a></p>

<a name="InstallGENTOO"></a><h3>Installing in Gentoo Linux :</h3>
Guayadeque is available in the main portage tree. For installation you first have to unmask the package.
<pre>echo "media-sound/guayadeque ~*" >> /etc/portage/package.accept_keywords</pre>
Now we are ready for installation:
<pre>emerge -av guayadeque</pre>

If you want the latest SVN you first have to check if layman is already installed:
<pre>emerge -av layman</pre>
Now you can add the overlay which contains an ebuild for the SVN-version:
<pre>layman -a dauleet</pre>
Installation as above by:
<pre>emerge -av guayadeque</pre>
For IPod support add the appropriate useflag before emerging:
<pre>echo "media-sound/guayadeque ipod" >> /etc/portage/package.use</pre>
<a name="InstallMAG"></a><h3>Installing in Magiea</h3>

Go to the package manager & install
<pre>Subversion
task-c++-devel</pre>

the dependencies:
run the below on a terminal
<pre>urpmi cmake wxGTK-devel sqlite3-devel libxml2-devel taglib-devel curl-devel libmp4v2-devel libflac-devel libdbus-1-devel libgstreamer-devel imagemagick libgpod-devel libindicate-devel</pre>

download the source tarball
http://sourceforge.net/projects/guayadeque/files/guayadeque/0.3.1/guayadeque-0.3.1.tar.bz2/download

Extract/uncompress the source files

run on a terminal as root
<pre>su</pre>
[enter password]
change directories[cd] to wherever the uncompressed files are
once there run
<pre>cmake .
make
make install</pre>

Guayadeque is then ready to use
open
set path to library
enjoy
<br><br>


<a name="InstallFEDORA"></a><h3>Installing in Fedora Linux :</h3>
<p>Guayadeque is not yet available in the Fedora repositories.  You can install Guayadeque by building from source code or via SVN following the instructions at the top of this page.  The dependencies listed there use Debian/Ubuntu package names though, so you will first need to install the dependencies using YUM.</p>

<p>Open a terminal and become root by entering the following.</p>
<pre>
su
your_password</pre>

<p>Now install the packages needed for building software from source by entering</p>

<pre>
yum groupinstall "Development Tools"</pre>

<p>Now install the rest of the packages needed to build Guayadeque.  Copy the following and paste into your terminal.</p>

<pre>yum install cmake gcc-c++ gettext wxGTK wxGTK-devel taglib-devel sqlite-devel libcurl-devel openssl-devel dbus-devel
gstreamer-devel flac-devel libgpod-devel subversion subversion-libs</pre>

<p>You are now ready to build Guayadeque by following the instructions at the top of this page using SVN or by directly downloading the source code.  In either case, skip the section on dependencies.  During the build process, you may notice an error complaining that libindicate was not found.  This is a package for the Ubuntu message window.  Guayadeque will build and run fine on Fedora without it.

<p>Now we have Guayadeque built and installed in our system. To start it go to <strong>Applications > Sound &amp; Video > Guayadeque Music Player</strong>.</p>
