
# TL;DR

```bash
sudo add-apt-repository -y ppa:webupd8team/atom # Atom
sudo apt-get -y update
sudo apt-get -y --force-yes install git openjdk-8-jre atom
apm install Parinfer editorconfig proto-repl ink proto-repl-charts

wget https://raw.githubusercontent.com/technomancy/leiningen/stable/bin/lein -P ~/bin
chmod a+x ~/bin/lein
echo 'export PATH="$HOME/bin:$PATH"' >> ~/.bashrc
lein
```
______

# Development environment

Software:
- git (duh!)
- [Leiningen](https://leiningen.org/) (project & build management)
- [Atom](https://atom.io/) (editor)

Atom plugins:
- [Parinfer](https://shaunlebron.github.io/parinfer/) (infers lisp's brackets)
- [editorconfig](http://editorconfig.org/) (consistent cross editor configuration see .editorconfig file)
- [proto-repl](https://atom.io/packages/proto-repl) (clojure REPL & integrated environment)
- [ink](https://atom.io/packages/ink) (used by proto-repl for richer UIs)
- (optional) [proto-repl-charts](https://atom.io/packages/proto-repl-charts) (generate charts from clojure data into Atom)

More advance Atom settings: https://git.io/atom_clojure_setup