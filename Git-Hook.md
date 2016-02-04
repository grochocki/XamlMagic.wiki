[Git Hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) allow you to execute scripts when certain actions occur. The `pre-commit` hook is run first, before you even type in a commit message. The `pre-commit` hook below will format all XAML files in a commit.

You can bypass execution of this hook with `git commit --no-verify`.

```sh
#!/bin/sh

# Define path to xmagic.exe
XMAGIC_PATH=

# Define path to XAML Magic configuration
XMAGIC_CONFIG=

echo "Running XAML Magic on committed XAML files"
git diff --cached --name-only --diff-filter=ACM  | grep -e '\.xaml$' | \
# Wrap in brackets to preserve variable through loop
{
    # Build list of files to pass to xmagic.exe
    files="";
    while read FILE; do
        if [ "$files" == "" ]; then
            files="$FILE";
        else
            files="$files,$FILE";
        fi
    done

    # Format XAML files
    $XMAGIC_PATH -f "$files" -c $XMAGIC_CONFIG
    exit 0
}
```