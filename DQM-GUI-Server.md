(how to create a DQM-GUI server using **lxplus**)

***

Document used: [Set up your GUI Server (Link)](https://twiki.cern.ch/twiki/bin/viewauth/CMS/DQMGuiForUsers#How_to_set_up_your_own_DQM_GUI_f)
1. Remember which machine you are using to create the server (i.e. lxplus1234). After establishing the server, you can log in to the same machine in your terminal by typing your_USERNAME@lxplus1234 .

2. Use bash and work in a new environment in which you have not sourced CMSSW before, and type the following:
> /bin/bash

> export PATH=$PATH:/bin:/usr/bin:/usr/local/sbin:/usr/sbin:/sbin

3. creating a local directory for the DQM GUI:
>mkdir -p /tmp/$USER/testGui

>cd /tmp/$USER/testGui

4. Start the development part of the server:
> source current/apps/dqmgui/128/etc/profile.d/env.sh

> $PWD/current/config/dqmgui/manage -f dev start "I did read documentation"

5. in order to find the hostname of your server, type:
> hostname

6. You may not be able to modify your firewall settings. use an ssh tunnel in this case. You can follow the document here for better understanding the ssh tunnel ([ssh tunnel](https://linuxize.com/post/how-to-setup-ssh-socks-tunnel-for-private-browsing/)).

7. Once set up, you can access the GUI on your web browser:
> http://localhost:8060/dqm/dev/

8. Once finished working, stop the server:
>  $PWD/current/config/dqmgui/manage -f dev stop "I did read documentation"

***

(how to create a DQM-GUI server using **Openstack**)

***

