1. SSH break-out:

    ```
    <enter>~.
    <enter>~?
    ```

2. Shadowed window screenshot in mac:

    ```
    command-shift-4 then hit <spacebar>, then click in the window
    ```

3. selecting a path when double clicking in Terminal.app in mac:

    ```
    command-shfit-doubleclick
    ```

4. Copy

    ```
    rsync -ave ssh ~/dev/ops-tools/ 192.168.16.131:dev/ops-tools/
    rsync -ave ssh rocketman1:/var/groupon/rocketman/emailconfig /var/groupon/rocketman/
    ```

5. Show hidden files in Finder:

    ```
    defaults write com.apple.finder AppleShowAllFiles TRUE
    killall Finder
    (to disable set to FALSE)
    ```

6. Show space-available at bottom of Finder windows:

    ```
    View > Show Status Bar
    ```

7. Bash loops

    ```
    % for h in accounting-{app1,app2,lb1,lb2,utility1,app1-uat,lb1-uat,utility1-uat}.tm; do ssh $h 'echo `hostname -f` `readlink /usr/local | cut -d/ -f4`'; done
    % i=0 ; while [ $i -ne 50 ]; do i=$(($i+1)); echo -n "=== $i ===" ; time curl http://assets1.grouponcdn.com/static/stylesheets/app/home/index-iFTURNG0.css -s -o /dev/null; done
    % for h in splunk{1,2,3,4,5,6,7}.snc1; do ssh $h 'hostname -f && df -h'; done
    % for h in 192.168.40.{70,71,84,85}; do echo -n "$h:"; ipmitool -I lanplus -H $h -U ADMIN -P ADMIN mc info; done
    % while : ; do echo foo ; sleep 5; done
    % sh -c 'while : ; do sh -c "date ; time curl -s http://config/host/dev1.snc1 -o /dev/null ; date" >> /var/groupon/pcaps/curl.1.log 2>&1 ; sleep 5 ; done'
    ```

8. cut use

    ```
    bin/add_package lockrun-2011.09.02_15.52 `grep lockrun hostclasses/*.yml | cut -d: -f1 | xargs echo`
    vim `git stat | grep modified | cut -d: -f 2`
    ```

9. Package/hostclass manipulation:

    ```
    date +%Y.%m.%d_%H.%M
    git stat hostclasses | grep modified | cut -d: -f2 | cut -d/ -f2 | cut -d. -f1 | awk '{print echo "git tag " $1 "-2011.09.02_16.48"}'
    ```

10. Finding non-ascii characters:

    ```
    find app  | xargs grep -P "[\x80-\xFF]" | awk -F':' '{print $1}' | sort | uniq -c
    ```

11. mv with shell expansion with {}

    ```
    0 eweathers@G12885(~) % mv .rvm{,.bak}
    0 eweathers@G12885(~) % echo .rvm{,.bak}
    .rvm.bak
    0 eweathers@G12885(~) % echo .rvm{.bak,123,1,1}
    .rvm.bak .rvm123 .rvm1 .rvm1

    for i in `ls -l /usr/bin/* | grep Ruby.framework | awk '{print $9}'`; do echo sudo mv `dirname $i`/`basename $i @`{,.bak}; done
    ```

12. Using diff+ssh in a single line to compare across hosts:

    ```
    diff <(ssh b1.west cat /etc/ssh/sshd_config) <(ssh b2.west cat /etc/ssh/sshd_config)
    ```

    That trick is called "process substitution".
    Here are some related tips:
      http://www.linuxtutorialblog.com/post/tutorial-the-best-tips-tricks-for-bash
      http://www.commandlinefu.com/commands/using/diff

https://github.groupondev.com/gist/eweathers/6899
13. tcpdumps:  (no -s 65535 needed on recent tcpdumps)

  (a) find dns requests (adjusted for being on hosts in terremark):
     sudo tcpdump -i eth1 -c3000 -l -n dst port 53 | grep api
       (thepoint@tm22-s00311)

     sudo tcpdump -i eth0 -c3000 -l -n port 3133

  (b) capture all data:

     sudo tcpdump -i eth0 -w /tmp/1.pcap

  (c) capture all data except port 22 (SSH):

     sudo tcpdump -i eth0 -w /tmp/1.pcap port not 22

  (d) capture just dns:

     sudo tcpdump -i eth0 -w /tmp/1.pcap port 53

  (e) find nfs requests

     sudo tcpdump -n -i any -c10000 dst port nfs | grep --line-buffered '"' | cut '-d"' -f2

  (f) print HTTP GET requests

     sudo tcpdump -A -i eth0 -vvv -s 500 'tcp port 80 and ip[2:2] > 40 and tcp[tcpflags] & tcp-push != 0 and dst port 80' -f

  (g) debugging ganglia's gmetad

     sudo tcpdump -w /tmp/gmetad.pcap -s 0 -vxli lo src host localhost and dst host localhost and dst portrange 8660-8777

  (h) capturing traffic for a particular source subnet

     sudo tcpdump -i eth0 -w /tmp/1.pcap src net 50.115.209.0/24

  (i) capturing traffic for a particular host with a particular port

     sudo tcpdump -i eth0 -w /tmp/1.pcap host 10.20.43.21 and port 22

  (j) capture multicast or broadcast

     sudo tcpdump -i eth0 -w /tmp/1.pcap -n "multicast or broadcast"

  (k) show outbound TCP traffic that is not SSH
  
     sudo tcpdump -i eth0 tcp and src host `ip address show dev eth0 primary | sed -n 's,^    inet ,,p' | sed 's,/.*$,,'` and port not 22


14. SSHing thru a bastion to another host using 2 different keys:
  ssh -i ~/.ssh/groupon.us_east.pem -o ProxyCommand='ssh b.east.groupon.com nc %h %p' root@10.96.149.213

    - The pem key here is for sshing into the 10.96.149.213 host as root.
    - My default ssh key is being used for executing the proxy command of sshing into the b.east.groupon.com host.

15. Find out which processes are listening on TCP ports on Mac:
  sudo lsof -P -i tcp | grep -i listen

16. Create SSH tunnel to a particular port on a server thru a bastion host:
  To use localhost:8001 to connect to port 80 of config1.snc1.
    ssh -L8001:config1.snc1:80 -qnN b1.snc1

  To use localhost:2200 to connect to port 22 of config1.snc1.
    ssh -L2200:blast1.snc1:22 -qnN b1.snc1

  Another version:
    ssh -f -N -L 50000:pit-util-dev1:50000 b1.snc1

17. Create a general HTTP proxy over an SSH tunnel thru a bastion:

  ssh -L 21785:127.0.0.1:21785 -R 21785:127.0.0.1:21786 -L3133:dev1:3128 b.west -qnN

  Then you set your HTTP proxy (in your app's config) to localhost:3133, and send your HTTP requests thru it, and they will be proxied out thru the final host specified (dev1.west in the case above).

  TODO: study the options here and grok them.
  NOTE: this cmd is created automatically using the autossh package and this cmd:

    autossh -M "20001" -f '-L3131:dev1:3128 b.west' -qnN

18. Translate Excel CSV to have unix-parseable newlines instead of ^M chars:

  tr -s '^M' '\n' < snc1-types.csv > snc1-types-newlines.csv

  (where ^M is entered as "ctrl-V-M")

  Alternatively:

  tr -s '\015' '\012'

19. History expansion in zsh
  http://www.acm.uiuc.edu/workshops/zsh/history/hist_expn.html

  !^ - first arg
  !$ - last arg

20. Printing last N commands in zsh, and getting the time spent in each:
  fc -D -l -1000

21. Printing all commands in zsh history:
  fc -l 1

22. Suppress command numbers in zsh history:
  fc -ln 1

23. add prefix to input lines coming in, and combine into a single line with the strings separated by spaces:
  some-cmd | perl -pe '$_ = "hostclasses/" . $_' | tr -s '\012' ' '


24. Fix broken ssh-agent forwarding that is blocking a deploy.  Try in a fresh shell:

  eval `ssh-agent`
  ssh-add
  (re-run your deploy command)

25. Ruby 1-liner to print a range of numbers in a comma sequence
  ruby -e '(51..75).each { |n| print "#{n}," }'
 Better (no trailing comma):
  ruby -e 'puts (51..75).inject{|s,n| "#{s},#{n}"}'

 works:
  for h in 192.168.64.{51,52,53,54,55,56,57,58,59,60,61,62,63,64,65,66,67,68,69,70,71,72,73,74,75}; do echo -n "$h:"; ipmitool -I lanplus -H $h -U ADMIN -P ADMIN power status; done
 does not work:
  for h in 192.168.64.{`ruby -e 'puts (51..75).inject{|s,n| "#{s},#{n}"}'`}; do echo -n "$h:"; ipmitool -I lanplus -H $h -U ADMIN -P ADMIN power status; done

26. Slow-running tail of large file across NFS to keep filehandle open:
  thepoint@tm50-s00123 ~ $ perl -e 'open my $fh, "/shared39/thepoint/sitemap.xml" or die; while(<$fh>) { print $_; select undef, undef, undef, 0.5 } close $fh'


For the record, here's the change he applied on both tm50-s00039 (NFS primary) and tm27-s00202 (warm backup):

27. See entire history of changes for a file:
    git log --follow -p <filename>

28. Debugging "rake test" tasks:
  a) use rdebug:
    http://www.offbyzero.com/resources/debugging_rails_rdebug
  b) print messages:
    $stderr.puts
  c) can run the test directly; e.g.,
    ruby test/colo_test.rb
  d) enable verbose output:
    rake test TESTOPTS="-v"

29. git: Show entirety of a file at a particular change (hash):

  git show <hash>:<path>

30. Generate SSH thumbprint from private key:
  ssh-keygen -lf <keyfile>

31. If you notice inconsistencies with order of output of "ls" cmds for files on different hosts, it is likely due to inconsistent locale settings.

32. If a username is longer than 8 characters, then "ps aux" will substitute the uid for username.
  Explanation for why "ps aux" shows a UID instead of the name touch_deploy

33. If linux is hanging after the "SELinux: Disabled at runtime" prompt, you probably have bad entries in /etc/fstab:
  http://www.spamstopshere.com/blog/2008/07/21/linux-hangs-at-selinux-disabled-at-runtime/

34. Connecting to someone's screen session in readonly mode:

35. Executing bash aliases in remote SSH cmd:

  bash -ic <cmd>

  http://stackoverflow.com/questions/1198378/ssh-command-execution-doesnt-consider-bashrc-bash-login-ssh-rc

  for h in {orders-db-master2.snc1,users-db1.snc1,users-db2.snc1,scrub-db1.snc1,scrub-db2.snc1}; do echo -n "$h: " ; ssh -T $h bash -ic hostclass; done

36. Screwed up terminal (e.g., missing cursor, cat'ed a binary file and screen is full of gibberish):

   reset

37. Debugging configurate script on the host:

  (download hostclass & host yaml into homedir, create temp dir for the configurate template output, point at config script dir holding problematics scripts)

  sudo env -i PATH=/usr/local/bin:/usr/bin:/bin /usr/local/bin/configurate -v mysql.yml zenmaster-db1.snc1.yml --template-outdir /tmp/configurate_template_outdir --config-dir /packages/installed/mysql-2012.01.18_23.00/config

38. Delete deferred mail from postfix (e.g., on our nagios hosts)

  [root@nagios1 log]# postsuper -d ALL
  postsuper: Deleted: 22718 messages

39. Restart network interface in gentoo:

  sudo /etc/init.d/net.eth1 restart

40. Checking your current "run level" in linux:

  /sbin/runlevel
  who -r

41. Reverse the lines in a file

  tail -r

42. Running sar

  sar -q -f /var/log/sa/sa25

  (figure out which file from the file timestamp)

43. Escape shell meta characters (from my-vip-flip on bzr)

   # Escape shell meta-characters
   for(my $i = 0; $i <= $#args; $i++) {
      $args[$i] =~ s|([^\w/:\-])|\\$1|g;
   }

44. top w/ resident memory in bytes:
    top -o res -b

45. disable/enable crontabs for current user:

  VISUAL="/bin/sed -i 's/^/# /' \$1" crontab -e

re-enable crontabs:

  VISUAL="/bin/sed -i 's/^# //' \$1" crontab -e

46. Checking whether a URL is marked for CDN caching (by going to the origin server):

 not cachable:
  curl -I "http://www-snc1.groupon.com/deals/pit-crew-tire?c=all&dl=d47388&p=0"
  returns header: Cache-Control: private, max-age=0, must-revalidate

 cachable by CDN:
  curl -I "http://www-snc1.groupon.com/chicago"
  returns header: Cache-Control: max-age=3354, public

47. fuser is akin to lsof

48. dmidecode

e.g., sudo dmidecode -s system-serial-number

49. Use SOCKS proxy to upload over SSH:

curl --upload-file $1 --socks5-hostname conduit.cybergroupon.net:1080 http://config/package/

50. single user mode:

  select kernel in grub list
  e
  edit kernel line, put "single" at end
  b

51. cat from stdin into a new file:

  % cat - > /tmp/foo.txt

  <paste>
  control-D  (EOF)

52. git: see file at specific revision:

git show e4f434489529854064b5818d4a728806f577326d:./haproxy.cfg.erb | diff - haproxy_rewards.cfg.erb

53. kill -QUIT <pid>

Get Java thread stack trace from running process

54. figlet - creating big ASCII text words on the console - ASCII art

  figlet -I2 gives directory where fonts are available

  e.g., /usr/local/Cellar/figlet/2.2.4/share/figlet/fonts

55. strace on Mac: dtruss -f

NOTE: didn't work well for "cap snc1 update_dns"

56. expanding shell syntax for HOSTS

cap roll HOSTS=`echo web-pod{2..5}-app{1..6}.snc1 | tr ' ' ','` MAX_HOSTS=6

57. ERB syntax checking

cat haproxy_config/config/templates/haproxy.cfg.erb | erb -x -T - | ruby -c

58. Shell globbing to exclude files:

  enable shell opt "extglob"
  ls hosts/!(pci*)

59. Teeing output to a file:

  command 2>&1 | tee logfile

60. Collaborating remotely:

  screen
  skype
  gotomeeting
  http://collabedit.com/
  https://github.com/Pita/etherpad-lite

61. Viewing only DNS A requests and responses via a Wireshark view filter:

  dns.qry.type == A or dns.resp.type

  dns.qry.type == A or (dns.resp.type and udp.length == 143)

    (check udp.length against the expected length of DNS responses (avoids inclusion of other responses like AAAA))

62. Network just totally broken in Mac, try these things:

  * Turned the wireless adapter off and on repeatedly
  * Remove /Library/Preferences/SystemConfiguration/com.apple.airport.preferences.plist.
  * Create a new Location in Network Preferences.
  * If specific networks cannot be joined, find them in Keychain Access, and remove them.

63. mpstat  -P ALL 2

64. netstat -su

65. cat /proc/interrupts

66. cat /proc/net/snmp

67. sar: options to enable:
  -S INT
  -S DISK
  -S XDISK
  -S SNMP  (Note that IPv4 statistics depend on sadc option "-S SNMP" to be collected. The following values are displayed (formal SNMP names between square brackets):)

68. Patches w/ git:

  git diff --no-prefix > patchfile
  patch -p0 < patchfile

  git diff > patchfile
  patch -p1 < patchfile

  git diff > patchfile
  git apply patchfile

  git format-patch master --stdout > fix_empty_poster.patch

69. git delete tag
  git tag -d ops-ns_public_config-2012.02.27_15.46
  git push origin :refs/tags/ops-ns_public_config-2012.02.27_15.46

70. invoking cmds thru cap

  HOSTS=webapp17.east COMMAND=hostname cap rolled tat invoke
  HOSTS=ns1.east,ns2.east COMMAND=whoami cap invoke

71. Loopback mounting an ISO:

  mount -t iso9660 source.iso -o loop /mnt/iso_files

72. Equivalent curl & wget cmds for reading a file quietly:

  wget -qO- URL
  curl -s URL

73. Getting "alias" cmds to work over remote SSH

  ????

74. Mac "Open" dialog shortcuts:

  Cmd-/
    Allows typing path (e.g., ~/.ssh/config)
  Cmd-Shift-.
    Toggles hidden directories


75. Finding and chowning files owned by a specific user
  # you could use something like "find / -ls | grep getaways" to identify all of that user's files
  chown -R getaways: /var/groupon/getaways/

  # This can be a way to churn through the files if there are a lot or you don't know exactly which files are supposed to be owned by that user:
  find <path> -user getaways -exec chown getaways: {} \;

76. Convert unix timestamp into human readable time:

  function unixtime() {
    perl -le "print scalar localtime $1"
  }

77. Check ruby process size (e.g., w/in test)

    pid, size = `ps ax -o pid,rss | grep -E "^[[:space:]]*#{Process::pid}"`.chomp.split(/\s+/).map {|s| s.strip.to_i}
    assert(false, "size: #{size}")

78. Install ack (ack-grep) on mac:

  http://mdskinner.com/resources/how-install-ack-mac

79. Tool for obtaining info about a server's underlying hardware from SMBIOS:

  dmidecode

  http://en.wikipedia.org/wiki/Desktop_Management_Interface
  http://en.wikipedia.org/wiki/System_Management_BIOS

80. Shell locking:

  #!/bin/sh
  LOCKFILE=/var/groupon/log/ops_deploy/s3sync.lock

  exec 200>$LOCKFILE
  if flock --exclusive --nonblock 200; then
    echo "Got lock.  Do something."
  else
    echo "Another instance is already running.  Exiting."
  fi

81. getting mtime of a file from unix cmd line:

  stat -c %y filename

  OR

  # Linux version of mtime (based on GNU stat)
  function mtime() {
    perl -e "print scalar(localtime(`stat -c %Y $1`)) . \"\n\""
  }

  OR

  # Mac version of mtime (based on BSD stat)
  function mtime() {
    perl -e "print scalar(localtime(`stat -f %m $1`)) . \"\n\""
  }

82. Secure erasing data:

  ATA has a SECURE ERASE option
  http://code.google.com/p/diskscrub/
  http://www.dban.org/

83. Synchronize 2 local directories using rsync (from 1 to another):

  rsync -avz --stats --exclude .git ~/dev/ops-tools-dns-*/ ~/dev/ops-tools-2

84. A10 Networks: disable pager ('more' behavior):

  terminal length 0

85.

  cut -f1-6,8- filename

86. VIM: change inside containment characters (e.g., #{afdafdasfd})

  inside the middle of the containment chars, do:
      ci{

   ({ being the containment char)

  Similarly, to delete everything inside containment characters, you can switch 'c' with 'd'; e.g.,
      di{

87. Delete photos from iPhone using Mac Application:

  Hook up phone to computer using USB cable
  Use ImageCapture application to select photos to delete
  Click Red X Icon at bottom left to delete

88. Deploy specific git revision via capistrano:

  cap $target deploy -s revision=$sha1

89.

  curl ifconfig.me
  curl ifconfig.me/all/json
  {"connection":"","ip_addr":"173.241.26.84","lang":"","remote_host":"","user_agent":"curl/7.21.4 (universal-apple-darwin11.0) libcurl/7.21.4 OpenSSL/0.9.8r zlib/1.2.5","charset":"","port":"59034","via":"","forwarded":"","mime":"*/*","keep_alive":"","encoding":""}

90. Delete deferred postfix emails:

  sudo postsuper -d ALL deferred

  (Useful when emails continue to trickle out of a host, e.g., from cronjob problems)

91. Check expiration date of cert

  openssl x509 -in cert -noout -enddate

92. ss -l
  listening sockets (like "netstat -plan | grep -i listen")

93.

  sed -i "s/usernameN.local usernameN/$etc_hosts_data/g" /etc/hosts

94. Hand edit /etc/passwd & /etc/group

  vipw
  vigr

95. List hosts with owners

bin/yawk 'puts "%s.%s %s" % [ d["hostname"], d["colo"], (d["owners"] || []).join(",") ]' hosts/web-pod*.snc1.yml | sort -V

96. TODO: string intersection between files via grep (i.e., multiple-grep)

97. Copy all files containing a specific string:

  grep -l 'elivered.*friedland' * | xargs -I {} cp {} /tmp/PRODOPS-908-text/.


98. git visual tool: gitk

99. Query DKIM record from DNS:

  dig +noall +answer TXT grpn-co-uk._domainkey.r.groupon.co.uk.

100. Find WiFi password stored on a Mac:

  Go to Applications --> Utilities --> Keychain Access.
  Search for your wifi network name. Double click the entry that pops up. Click on the show password box.

101. Set operations for string files on unix CLI

  http://www.scribd.com/doc/8643762/Set-Operations-in-Unix-Shell
  e.g.,
    set union:         sort set1 set2 | uniq
    set difference:    sort set1 set2 | uniq -u
    set intersection:  sort set1 set2 | uniq -d

102. Get total space used for a set of files:

  du -shc file1 file2 file3 | tail -n 1

103. VIM: delete/change from current prompt up to another character

  df<somecharacter>
  dt<somecharacter>
  (dt —> delete til)
  (df —> delete thru ... or "fru"

104. htop

  (a) configuration file (~/.htoprc)
  (b) tips:
    http://www.thegeekstuff.com/2011/09/linux-htop-examples/
    http://www.freesoftwaremagazine.com/articles/htop_tip_top_ncurses_interactive_tool_system_monitoring_your_desktop

105. SQL join explanations:

  http://www.codinghorror.com/blog/2007/10/a-visual-explanation-of-sql-joins.html

106. Safari tab selection (making it suck less):

  https://github.com/rs/SafariTabSwitching

107. Better Touch Tool for Mac to allow snapping and auto-resizing of windows:

  http://blog.boastr.net/?page_id=1722

108. UTC Menu Clock:

  https://github.com/netik/UTCMenuClock
    NOTE: I have a modified version from Andrew Ho that has no ticking-seconds: it's in my dropbox account, in the "Mac Programs" folder

109. Enable Safari Debug menu:

  (Terminal)# defaults write com.apple.Safari IncludeInternalDebugMenu 1
  Then relaunch safari

110. Function in Google Docs Spreadsheet (using IF with AND):

  =IF(AND(B2 = "snake", C2 <> "yes"), "YES", "no")

111. Search in Mac Finder: default to "this folder", instead of "this mac":

  http://superuser.com/questions/365731/finder-how-to-make-default-search-in-folder-the-current-folder

112. Do not put % into cron lines; e.g.,
 $(($RANDOM\%30))

113. Handle gigantic dirs (tons of contained files)
  http://www.olark.com/spw/2011/08/you-can-list-a-directory-with-8-million-files-but-not-with-ls/

114. Typing various chars on Mac:

http://tlt.its.psu.edu/suggestions/international/accents/codemac.html

  ¿: shift-option-?
  ñ: alt-n,n

115. yawk trick: avoid lots of if logic with rescue

Perhaps this is super obvious to everybody but me, but this empty rescue statement saved me a ton of "if" logic, which is ugly when concatenated together in a one-liner:

  bin/yawk 'begin puts "#{d.hostname}.#{d.colo}: " + d.monitors.iostat.shell_command; rescue; end' hosts/*

Or: "Show me the hostname.colo and shell command of all hosts which have overridden the iostat monitor from their hostclass"
This can be shortened even further by using the "inline rescue"...

  bin/yawk 'puts "#{d.hostname}.#{d.colo}: " + d.monitors.iostat.shell_command rescue nil' hosts/*


116. To edit a cmdline string directly in vim

  ctrl-x ctrl-e
  EDITOR=vim

117. Apache: disable keepalives (to avoid requiring clients to send "Connection: close" HTTP header)

  http://httpd.apache.org/docs/2.2/mod/core.html#keepalive

118. Looking for logs in Mac?  Console.app is your friend.

119. Ruby Gem File inclusion failure:

  require 'net/ssh' not working for ya?  How about require 'whatever'?

  Could be that you need to require 'rubygems' first!

    http://docs.rubygems.org/read/chapter/3
    http://guides.rubygems.org/what-is-a-gem/

120. generating email and sending over SMTP
  swaks: swiss army knife smtp
   e.g., ~/bin/swaks --to eweathers@groupon.com --server email-msys.snc1 --port 2400
  smtp-source: send crafted smtp messages (part of postfix)
  xtress: load testing suite for smtp

121. Get vi-mode in bash to work better:

  http://www.jukie.net/bart/blog/20040326082602

  # ^l clear screen
  bind -m vi-insert "\C-l":clear-screen

  # allow all readline clients to use vi-mode too
  set editing-mode vi
  set keymap vi
  set convert-meta on

122. Gmail slowness?

  * disable/remove boomerang browser add-on
  * disable the "3rd party access" authorization within your account for b4g.baydin.com  (that's boomerang for gmail's domain):
        http://support.google.com/accounts/bin/answer.py?hl=en&answer=41236
  * disable ALL mail applications that were using IMAP to access gmail.  For me that meant Mail.app on MacBook, iPad, iPhone.
    For iPad, iPhone, just did this:
         Settings > Mail, Contacts, Calendars > eweathers@groupon.com > Mail > Off

123. pdsh : distributed ssh, executes cmd on multiple hosts

  pdsh -w email-msys[1-6].snc1 df -h

124. Finding memory hog proceses:

  watch -n 30 top -c -o res -b >> mem.log

125. Clear / delete / remove IP address completely from interface

  So, if you have a pre-existing IP config on an interface, say eth1, and then you just remove that config, the
  IP config will linger on (visible in output of both ifconfig && ip addr), even though there is no ifcfg-eth1 script in
    /etc/sysconfig/network-scripts
  To fully remove the IP address from the interface, it is insufficient to just restart networking,
  nor can you just down and up the interface.  Nor can "ifconfig del" help you.
  You need to use "ip addr del", or you need to set the IP to 0.0.0.0:
    http://superuser.com/questions/153559/clear-ip-address-of-ethernet-interface
  i.e.,
    ip addr del 1.2.3.4 dev eth1
    ifconfig eth1 0.0.0.0

126. du and df being out of sync:
  Explanation:

    du will not show space used by files that are deleted from the filesystem (e.g., with rm)
    but are still being held by a process, since they are not reachable thru the directory
    tree anymore.  But the space is not reclaimed by the filesystem until all references to a
    file are gone.

    df will still show the space as being used until the references are gone.

  Find the dangling references:

    sudo lsof | grep '(deleted)'

127. Getting cmd line text into Mac's paste buffer:

  echo "foo" | pbcopy

128. Make Safari less sucky:

http://www.machangout.com

129. getting info on what the CPU/IO/memory is doing:

  mpstat -P ALL 1
  iostat -mtx 1
  vmstat 1
  htop

130. split CSV list into separate lines with line-number prefixes:

      % echo 'foo,bar,baz' | tr ',' '\n' | nl -ba -s') '
           1) foo
           2) bar
           3) baz

131. working with git branches:

  http://stackoverflow.com/questions/1519006/git-how-to-create-remote-branch
  http://sandofsky.com/blog/git-workflow.html

132. paste cmd to combine multiple lines

  echo "foo\nbar" | paste -s -d' ' -

133. use awk as the opposite of paste cmd; i.e., to rip a each line from a file apart into multiple lines

  echo 'email-msys1 10.0.0.1' | awk '{print "- address: " $2":2525", "\n  name: " $1}'

134. storing text records in DNS that are greater than 512 bytes

20120113._domainkey.google.com. 86400 IN TXT "k=rsa\; p=MIIBIjANBgkqhkiG9w0BAQEFAAOCAQ8AMIIBCgKCAQEAp5kQ31/aZDreQqR9/ikNe00ywRvZBFHod6dja+Xdui4C1y8SVrkUMQQLOO49UA+ROm4evxAru5nGPbSl7WJzyGLl0z8Lt+qjGSa3+qxf4ZhDQ2chLS+2g0Nnzi6coUpF8r" "juvuWHWXnzpvLxE5TQdfgp8yziNWUqCXG/LBbgeGqCIpaQjlaA6GtPbJbh0jl1NcQLqrOmc2Kj2urNJAW+UPehVGzHal3bCtnNz55sajugRps1rO8lYdPamQjLEJhwaEg6/E50m58BVVdK3KHvQzrQBwfvm99mHLALJqkFHnhyKARLQf8tQMy8wVtIwY2vOUwwJxt3e0KcIX6NtnjSSwIDAQAB"

135. Find which filesystem a file or directory resides within:

  [root@email-util1 log]# df -PTh /var/groupon/rocketman/log
  Filesystem    Type    Size  Used Avail Use% Mounted on
  /dev/sda3     ext3     48G   42G  3.0G  94% /

  [root@email-util1 /]# df /var/groupon/rocketman/log
  Filesystem           1K-blocks      Used Available Use% Mounted on
  /dev/sdb1            1133279828 536728136 538055816  50% /data

136. To get all git tags

  git fetch --tags

  git pull does not get all tags but only those reachable from the current branch heads. However, git pull --tags fetches all tags and is apparently equivalent to git fetch --tags.

137. Calculate time difference with respect to timezones

  http://www.wolframalpha.com/input/?i=13+hours+54+minutes+before+4%3A22AM

138. Run repeated DNS queries 10 times a second, saving the timing and result to a file & stdout using tee:

  while true; do date && (time dig @10.20.253.33 A ns1.snc1 +short +timeout=30) 2>&1 | tee -a dns.log; sleep 0.1; done

139. Use dig to perform reverse DNS lookup of 50.115.214.1:

  % dig +short PTR 1.214.115.50.in-addr.arpa
  mta1l1.r.grouponmail.co.uk.

140. Strace

  sudo strace -tt -s 1024 -o strace.log -ffv -p 16802 -x

    -x ==> print all non-ASCII in hex format

141. File where network preferences are stored on Mac (as of Lion):

    /Library/Preferences/SystemConfiguration/com.apple.airport.preferences.plist

140. Join all lines in a file

  cat file | tr -d '\n'

141. DKIM validator tool

  https://9vx.org/~dho/dkim_validate.php

142. Convert unix timestamp to human-readable time:

  date -d @1360370800

143.

  curl --socks5-hostname conduit:1084 http://grapher/dashboard/144

144. Does not exist: DNE: ¬∃

145. Named / bind debugging:

  sudo rndc dumpdb -all

146. putting process in background:

  <some-cmd>
  control-z
  bg
  disown -h

147. find files of at least X bytes or at most X bytes (example use 4KB):
  at least:
    find . -type f -size +4096c
  at most:
    find . -type f -size -4096c

148. list all files with contents from a dir

  find . -type f -print | while read filename; do echo -n "$filename: " ; cat "$filename" ; done

149. how to daemonize a process:

  http://www.itp.uzh.ch/~dpotter/howto/daemonize

  To properly daemonize, the following steps must be followed.

    The fork() call is used to create a separate process.
    The setsid() call is used to detach the process from the parent (normally a shell).
    The file mask should be reset.
    The current directory should be changed to something benign.
    The standard files (stdin,stdout and stderr) need to be reopened.

  Failure to do any of these steps will lead to a daemon process that can misbehave. The typical symptoms are as follows.

    Starting the daemon and then logging out will cause the terminal to hang. This is particularly nasty with ssh.
    The directory from which the daemon was launched remains locked.
    Spurious output appears in the shell from which the daemon was started.


150. Frank's compulsory guide to postal addresses:

  http://www.columbia.edu/~fdc/postal/

  Lists address formats for most (all?) countries

151. calling shell command (e.g., foo) directly without aliases or functions:

  command foo

152. problems with safari & fuzebox

  Finder > Go > Hold Option & Click Library
  Search for "safari" remove all of the plist files

153. pkill without pkill: # From: http://en.wikipedia.org/wiki/Kill_(command)

  kill `ps --no-headers -C firefox -o pid`

154. stop using "bundle exec"

  https://github.com/mpapis/rubygems-bundler

155. too many sockets in CLOSE_WAIT state (e.g., in unicorn)

  $ sudo lsof | grep CLOSE_WAIT | wc -l
  27405

  What is the other end of the CLOSE_WAIT sockets?  
  Could you paste a sampling of "sudo netstat -alnp | grep CLOSE_WAIT | grep unicorn"?  
  Does the situation change if you disable keepalive at the nginx or app level? (send "Connection: close" header)

156. What process string do pkill & pgrep & killall search through?

  http://askubuntu.com/questions/27501/whats-the-difference-between-killall-and-pkill

  By default:

    /proc/<PID>/stat

  If you use "-f" with pkill & pgrep, then it looks through:
  If you use "

    /proc/cmdline


157. Comparing version numbers in ruby

  http://stackoverflow.com/questions/2051229/how-to-compare-versions-in-ruby

  Gem::Version.new('0.4.1') > Gem::Version.new('0.10.1')

  richer: https://github.com/dazuma/versionomy
  
  
158. Use tcp device to make HTTP requests in the shell, just using exec, echo, & cat

  exec 3<>/dev/tcp/www.groupon.com/80 && echo -e "GET / HTTP/1.1\r\nhost: http://www.groupon.com\r\nConnection: close\r\n\r\n" >&3 && cat <&3

159. Use iftop with tcpdump filters to find if traffic has stopped to a service

  sudo iftop -P -N -f 'dst portrange 5000-5049'

160. mou --> good for markdown wysiwyg editing, and then you can use pandoc to convert to mediawiki

161. Mac Top Menu Bar frozen?

  killall SystemUIServer

  http://apple.stackexchange.com/questions/39219/what-should-i-do-when-the-menu-bar-seems-frozen-unresponsive

162. Tail a file that hasn't yet been created:

  tail --follow=name <filename>

163. Determining which processes have various TCP connections on Mac (since "netstat -pan" fails)

  lsof -n -i4TCP -P

164. memcache top
  
  mctop

165. prevent logins

  sudo touch /etc/nologin
    (Actually, need to double check that, I think it varies greatly between BSD and Linux)

166. Shell enhancements for Git (zsh, bash):

  http://nuclearsquid.com/writings/git-tricks-tips-workflows/
  http://stackoverflow.com/questions/1128496/to-get-a-prompt-which-indicates-git-branch-in-zsh

  http://dmytro.github.io/2012/11/27/unobtrusive-git-prompt.html

  http://stackoverflow.com/questions/6623649/disable-auto-completion-of-remote-branches-in-git-bash/

  http://stackoverflow.com/questions/12175277/disable-auto-completion-of-remote-branches-in-zsh

167. Make yourself admin on a Mac (Mountain Lion)

  I just got a new MBAir from IT and they didn't set my account up as a computer admin.  This made it so I couldn't change security settings (like FileVault), set up the VPN, or install certain software.

  The best solution is to have IT set you up as an admin, but if that's not an option (I'm working from home today), here's how to do it:

  1) shut down the computer
  2) boot into single-user mode by holding down CMD-s as you power on the computer
  3) when it's done booting, run these commands:

  # fsck -fy
  # mount -uw /
  # launchctl load /System/Library/LaunchDaemons/com.apple.opendirectoryd.plist
  # sudo dseditgroup -o edit -a yourlogin -t user admin
  # sudo dseditgroup -o edit -a yourlogin -t user wheel
  # reboot

  4) When the machine is done booting, log in and now you're an admin!


  http://steinkamp.us/934/single-user-admin-on-os-x-mountain-lion

168. Get your host's public-visible NAT IP

  # curl icanhazip.com
  # wget -q -O- icanhazip.com

169. Avoid clearing/polluting disk cache with a periodic process that scans a filesystem

  nocache ionice -c3 nice long_running.sh

    http://packages.debian.org/sid/nocache

170. Avoid data changes being synced to disk

  eatmydata 

    http://packages.debian.org/sid/eatmydata

171. Set default shell in mac:

  chsh -s /bin/zsh
  chsh -s /usr/local/bin/fish   # http://fishshell.com/
  
172. Combine output from 2+ cmds into 1 stream by using a sub-shell which concatenates output into 1 stream:

  (foo; bar;) | baz

  Tests of it not being interleaved:

  (yes foo | head -n 50000; yes bar | head -n 50000;) > /tmp/5
  (seq 0 99999; seq 1000000 1099999) > /tmp/5

173. The "suck" effect for minimizing a window on OS X
  You can choose between the "scale" or "genie" effect when you minimize a window on your Mac. But there's a secret third choice called "suck."
  Start up Terminal and type "defaults write com.apple.dock mineffect -string suck" and restart your computer. The new effect is activated.

    Read more: http://www.businessinsider.com/mac-os-x-easter-eggs-2013-4?op=1#ixzz2n14Nkjf6

174. copy and paste issues on Mac
  By default:  command-shift-v  :  Paste and Match Style

  Can supposedly change to command-v doing "Paste and Match Style" by doing this:

    defaults write .GlobalPreferences -dict-add NSUserKeyEquivalents "Paste and Match Style" -string "@v"

  http://www.macstories.net/tutorials/customize-your-macs-paste-and-match-style/

175. Emoji unicode characters that render as crossed out mushroom:

  http://graphemica.com/search?q=%F0%9F%8D%84%E2%83%A0

176. Get first and last lines from the output of a command

  (curl -s -i http://localhost:8999/heartbeat.txt | tee /dev/fd/3 | head -n 1) 3> >(tail -n 1)

  http://stackoverflow.com/questions/8624669/unix-head-and-tail-of-file

177. Sound an alert from a terminal (causes beep sound and puts a bell icon in Terminal.app tab title)

  printf '\7'

178. Smart Questions: follow-up with solution:

  http://www.catb.org/~esr/faqs/smart-questions.html#followup

179. Install specific version of something in brew (e.g., to downgrade git):

  http://stackoverflow.com/questions/3987683/homebrew-install-specific-version-of-formula

180. cmds that go through pager have escape codes instead of colors

  http://unix.stackexchange.com/questions/64927/git-diff-displays-colors-incorrectly

  git config --global core.pager 'less -R'

181. slabtop

    ```
    slabtop
    ```

    Figuring out what "kernel slab cache" memory is being used for.
    http://www.toofishes.net/blog/linux-command-day-slabtop/

182. Get a file's rename history in git

    ```
    git log --format='%H%%' --name-only --follow -- hosts/kafka-08-broker1-staging.snc1.yml | gsed ':a;N;$!ba;s/%\n\n/ /g' | awk '{print $2}' | uniq
    ```

183. Work with JSON on the command line.

    ```
    jq
    ```
    http://stedolan.github.io/jq/tutorial/

184. Run previous command with sudo

    ```
    sudo !!
    ```

185. Substitute in previous command's final argument
  
    ```
    !$
    ```


186. Get the number of connections to a port; e.g., 2181

    ```
    % ss -a -t -n state connected src :2181 | wc -l
    37
    ```

187. Bash shell expansion

    http://wiki.bash-hackers.org/syntax/expansion/brace
    ```
    foo{1..15}
    foo[1-9]  # cannot do foo[1-15], since that expands to foo1,foo5; i.e., the square bracket syntax is useful only with single characters
    ```

188. echo -n is bad emkay, use printf "%s" instead

    https://github.com/git/git/commit/19c3c5fdcb35b66b792534c5dc4e8d87a3952d2a

    POSIX-compatible, portable method for printing a string without a newline is:
    ```
    printf "%s" "text"
    ```
    instead of 
    ```
    echo -n "text"
    ```

