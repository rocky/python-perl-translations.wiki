## pulling in Python modules (Perl Packages)

    import xxx

is roughly:

    use 'xxx'; 

And remember the semocolon.


    from xx import yyy

is roughly:

    use 'XXX' qw(yyy);

## debuggers, debugging, interactive shell

    import pdb; pdb.set_trace()

is roughly:

    use Enbugger; Enbugger->stop;

    $ python # or ipython

is roughly:

    $ re.pl   # cpan install Devel::REPL

For running a debugger: 

    python -mpdb xxx.py

is roughly:

    perl -d xxx.pl


But of course I have written a fancy debugger for Perl just I have for Python. So 
[`trepan2`](https://pypi.python.org/pypi/trepan2) or [`trepan3k`](https://pypi.python.org/pypi/trepan3k/) is roughly [`trepan.pl`](https://metacpan.org/pod/Devel::Trepan) 

