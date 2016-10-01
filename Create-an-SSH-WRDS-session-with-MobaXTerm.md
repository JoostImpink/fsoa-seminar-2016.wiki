## Create an SSH WRDS session with MobaXTerm

### Installing

Download home edition (installer) on the right: http://mobaxterm.mobatek.net/download-home-edition.html

### X11

Make sure to disable X11 by clicking on the green 'X' in the upper right corner. The color should change to red (turned off).

### Adding a session

To add a session, click the icon 'Session' in the upper left corner (first icon on the left), select 'SSH' for session type and provide the following information:

- remote host: wrds-cloud.wharton.upenn.edu
- username: `your wrds username` (check 'specify username')

![new session](https://github.com/JoostImpink/fsoa-seminar-2016/blob/master/wiki_images/mobaXterm%20new%20session.png)

### Login

After logging in, it shows your files on WRDS in the left panel, and the terminal on the right.
 ![login](https://github.com/JoostImpink/fsoa-seminar-2016/blob/master/wiki_images/MobaXTerm%20wrds%20login.png)

### Quick test

In the terminal, create a new (empty) file with the `touch` command: `touch mytestfile.txt`

Refresh the left panel, it should show the file with a zero size. Then, doubleclick the filename in the left panel, this should open a text editor on your computer. When you save the file, MobaXTerm will update the file on WRDS. To see this, type: `cat mytestfile.txt` on WRDS. 




