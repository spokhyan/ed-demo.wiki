Setup Environment Variables

Mac:

echo $SHELL
/bin/zsh

On macOS 10.15 Catalina and later, the zsh is the default Terminal shell, and we can set the $JAVA_HOME environment variable in either ~/.zshenv or ~/.zshrc.

Open the ~/.zshenv

nano ~/.zshenv

export JASYPT_PASS_ENC_KEY=****

source ~/.zshenv

print the value of ENV Var to confirm

echo $JASYPT_PASS_ENC_KEY


Attempt update of login bash profile on OSX...

Added sdkman init snippet to /Users/santoshpokhyan/.bash_profile

Attempt update of zsh profile...

Updated existing /Users/santoshpokhyan/.zshrc

curl -s "https://get.sdkman.io" | bash 
