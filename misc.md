The overall syntax of a conversion specification is:

           %[$][flags][width][.precision][length modifier]conversion

Combination of + and ' '

The + and ' ' flags are mutually exclusive:

    If both are specified, the '+' flag takes precedence and the ' ' flag is ignored.

    c

printf("%+ d", 42);  // Output: +42 (space ignored)

https://42born2code.slack.com/archives/CMX2R5JSW/p1575201325395300?thread_ts=1575201325.395300&cid=CMX2R5JSW

https://42born2code.slack.com/archives/CMX2R5JSW/p1640514630279700?thread_ts=1640514630.279700&cid=CMX2R5JSW

So, I added in libftprintft.h at the end of the function prototype
int ft_printf(const char *fmt, ...)__attribute__((format (printf, 1, 2)));
https://42born2code.slack.com/archives/CMX2R5JSW/p1701861257873009?thread_ts=1701861257.873009&cid=CMX2R5JSW

https://42born2code.slack.com/archives/C04C5N7EWS2/p1702050889703839?thread_ts=1702050889.703839&cid=C04C5N7EWS2