##Working with the master branch (git status, pull, add, commit, push)

### Getting the status of git

To see what files have changed, and if there are changes ready to be committed: `git status`. Make sure you have navigated in the project folder (`pwd` will give the path of the current folder).

### Pull in changes

With `git status` you see the local changes. To retrieve updates from github: `git pull`.

### Adding and committing

Making changes to a repository is a 3-step process:

- `git add <filename>' to add a filename (or `git add -A` to add everything)
- `git commit -m "<description>"` to commit it locally
- `git push` to push the local commit to the github repository

### Changes made

To check how a file is different from the repository (before committing): `git diff <filename>`

### Undo changes

If you have made changes to a file that you want to discard, use git checkout. For example, if you changed somecode.sas, and want to undo these changes, type `git checkout somecode.sas`.

If you have already added the changes (with `git add somecode.sas`), then do `git reset HEAD somecode.sas` followed by `git checkout somecode.sas`.

### Example

Connect to WRDS using MobaXTerm, create a test directory (`mkdir test`), navigate into this directory (`cd test`) and clone your repository `git clone git@github.com:JoostImpink/mynewrepository.git` (with your username/repository name).

Navigate inside the repository `cd mynewrepository` (user your repository name). Create a new empty file with `touch mytest.sas`. In MobaXterm, left panel, doubleclick this file (or right-click and select a text editor of your choice).

In the text editor, copy/paste the following:

````sas
/* Initial dataset */
data a_firms (keep = gvkey fyear tic conm sich sale ni at prcc_f csho);
set comp.funda;
/* Require fiscal year to be 2014 and 2015 (two years needed to compute sales growth) */
where fyear IN (2014, 2015);
/* General filter to drop doubles from Compustat Funda */
if indfmt='INDL' and datafmt='STD' and popsrc='D' and consol='C' ;
run;

/* Sort (probably already sorted by gvkey and fyear) */
proc sort data=a_firms; by gvkey fyear;run;

/* Filter firms */
data b_strongfirms;
set a_firms;
/* Get previous year sales using IFN function: IFN (condition, value if true, 
value if false, value if missing). Period (.) means missing, so if the gvkey is 
not the same, and fyear is not the next year, set sale_lag to missing
*/
sale_lag = ifn(gvkey=lag(gvkey) and fyear=lag(fyear)+1, lag(sale), . );  
/* Positive sale_lag, positive assets */
if sale_lag > 0 and at > 0;
/* Non-missing net income, assets, (lagged) sales, stock price or #shares. 
cmiss function computes #missing variables */
if cmiss ( of ni at sale sale_lag prcc_f csho) eq 0;
/* Minimum market cap */
if prcc_f * csho > 1000;
/* return on assets */
roa = ni / at;
/* Minimum return on assets */
if roa > 0.05;
/* sales growth */
growth = sale / sale_lag -1;
run;

/* Print */
proc print data=b_strongfirms (obs=10); run;
````

Save this file in your text editor. MoboXTerm will sync the file on WRDS. To verify, type `cat mytest.sas`.

Add this file to your repository: `git add mytest.sas`

Commit this file to your repository: `git commit -m "added mytest"`
 
Push the changes to github: `git push`.

Visit your repository on github.com. The new file should appear there. 

On github, click 'create new file'. Give it a name and some content, click 'commit new file'. On WRDS, type `git pull` and `ls`; the new file should appear.