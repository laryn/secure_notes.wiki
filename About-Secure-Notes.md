The **Secure notes** module was designed to solve the problem of transferring sensitive data between people. While there are many good solutions for this (PGP, SSH, TrueCrypt, etc) it is often the case that one or more of the parties are non-technical or unable to install new software. In this case, it is possible to allow transfer of this data by storing it in Backdrop.


## Uses

Secure notes allows any content type to be made into a secure drop point. To authorize a user to create a secure note, generate a token and email it to them. This is very similar to the way users can reset a password. The one time link will allow them to create a node even though they do not have access to the site in any other way.

If you need to send a secure note to someone, generate a similar one-time use access link and they can then view a specified piece of content, once and only once.