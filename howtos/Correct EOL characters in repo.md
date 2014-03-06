If a repository is not initially set up to properly handle changing End Of Line characters (e.g. from different OS platforms) git can become confused about whether or not files have been modified. To fix this after the repository has been in use, follow the steps below.

**TIP:**
>Performing steps 1 and 2 below when the repository is first created should avoid this problem - and eliminate the need for step 3.

## Step 1: Add a .gitattributes file

The following contents should be sufficient

```bash
*	text=auto
```

but you may want to include specific instructions for known/expected filetypes. For example:

```bash
...
*.cs		eol=crlf
*.cshtml	eol=crlf
*.csproj	eol=crlf
...
```

See also

-	[[Default .NET gitattributes]]

## Step 2: Set autocrlf to true

```bash
$ git config core.autocrlf true
```

## Step 3: Reset the EOL character on all text files

### Method 1

From the [.gitattributes documentation](https://www.kernel.org/pub/software/scm/git/docs/gitattributes.html).

```bash
$ rm .git/index     # Remove the index to force git to
$ git reset         # re-scan the working directory
$ git status        # Show files that will be normalized
$ git add -u
$ git add .gitattributes
$ git commit -m "Introduce end-of-line normalization"
```

### Method 2

This is the method we used before finding the documented solution above.

1.	Create an orphan branch.
2.	Delete all files from the orphan branch.
3.	change back to the original branch.

```bash
(dev)$ git checkout --orphan tempBranch
# WARNING: Using bash 'rm' can delete files not protected by source control
(tempBranch)$ git rm -rf *
(tempBranch)$ git checkout dev
```

This will force git to re-create all the files for the repository in the working folder. If any files need to be add/committed, do so. These should all be EOL changes. After committing (with the correct configuration settings in place), all files should now behave properly with regards to EOL characters.
