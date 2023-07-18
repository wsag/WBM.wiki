Accessing the server requires a terminal window and editor on your local computer. This page gives examples of programs that can be used to do so. This guide was developed for the use during the 2023 WBM User Community Meeting (July 18-19, 2023), which used the local server at UNH. The parameters or requirements may vary between institutions and servers.

For the WBM User Community Meeting we want you to be able to edit files directly on the WSAG UNH server while at the meeting. For this we are planning to use the editor ‘gedit’ that has been installed on our local server. To view and modify the files in your home area, on the server, we are going to need you to have access to a terminal window and an editor on your laptop. You will also need openssh in order to connect to the server. The tools you need to install will be different, depending on what operating system you are running and there are many alternative ways to go. Because most of you will likely prefer the use of an editor with a graphical user interface and also possibly run some other tools (such as ncview, qgis), you also will  need to install some version of the X windows server. For X forwarding using SSH to function, your laptop must be running an X server program. The X server program is what manages the interaction between the remote application (the X client) and your computer's hardware. X windows server functionality is not typically available by default on Windows and MacOS. Most linux installations however will have it. Although you may already have it installed on your system. If not, below is a list of what can be used to satisfy the requirements for the workshop. (Note, the vi and emacs editors will also be available on the server.) If you already use ssh and X windows for your work on your laptop, then you should be all set and not need to install anything.

Windows (10 or later)

Install mobaxterm from [https://mobaxterm.mobatek.net/](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fmobaxterm.mobatek.net%2F&data=05%7C01%7CLara.Munro%40unh.edu%7C33fd5592ebe245de087308db856ccd27%7Cd6241893512d46dc8d2bbe47e25f5666%7C0%7C0%7C638250474562700321%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=ksaOdxuVru%2FkfxMCe6HP5xAjzjxWtNBhE2bvfGlMLbE%3D&reserved=0) The free version should be adequate

Windows 10 comes with an implementation of OpenSSH that's enabled by default.

MacOS (10.9 or later required)

Install xquartz from [https://www.xquartz.org/](https://nam12.safelinks.protection.outlook.com/?url=https%3A%2F%2Fwww.xquartz.org%2F&data=05%7C01%7CLara.Munro%40unh.edu%7C33fd5592ebe245de087308db856ccd27%7Cd6241893512d46dc8d2bbe47e25f5666%7C0%7C0%7C638250474562856607%7CUnknown%7CTWFpbGZsb3d8eyJWIjoiMC4wLjAwMDAiLCJQIjoiV2luMzIiLCJBTiI6Ik1haWwiLCJXVCI6Mn0%3D%7C3000%7C%7C%7C&sdata=a%2BP%2FfHOGEhza%2F6jDJkUyZY8BcRzyedBegnlEcZQhcPI%3D&reserved=0)

MacOS comes with SSH server. It is the terminal application.

Linux (Most likely already installed)

CentOS/RHEL 7 orFedora

sudo yum -y install openssh-server openssh-clients

sudo yum install xorg-x11-server-Xorg xorg-x11-xauth xorg-x11-apps xterm

Ubuntu

apt-get install openssh-server -y

apt-get install xorg -y
