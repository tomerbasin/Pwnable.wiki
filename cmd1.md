Flag: mommy now I get what PATH environment is for :)

Two things. First the environment changes, that means that if I want to use "cat" I have to specify exactly where it is - /bin/cat. The second, There is a filter on the input I enter. This means nothing with the words "flag", "tmp" or "sh" is allowed. So I had to mask it. I used '' in the word flag, because bash filters out '' and this is the command line: ./cmd1 "/bin/cat fl\\ag"

Another option is to use quotations on the word flag, like such: ./cmd1 "/bin/cat 'fl'ag"

Yet another option is to rewrite the path variable: ./cmd1 "export PATH="/usr/local/sbin:/usr/sbin:/sbin:/usr/local/bin:/usr/bin:/bin:/usr/local/games:/usr/games"; cat fla\\g"