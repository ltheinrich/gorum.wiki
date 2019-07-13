To administrate your Gorum instance you can use [clig](https://github.com/NathanNr/gorum-clig).
It is the Command-line interface for Gorum.

First you need to download clig from the [releases page](https://github.com/NathanNr/gorum-clig/releases).
> wget -O clig COPIED_URL && chmod +x clig

And that's it, now you can start using clig.
To get a list of arguments and commands/actions, type:
> ./clig -help

To connect to the Gorum instance's PostgreSQL database, you need to use the following arguments.
> ./clig -dbhost _POSTGRESQL_ADDRESS_ -dbuser _POSTGRESQL_USERNAME_ -dbpass _POSTGRESQL_PASSWORD_ -dbname _POSTGRESQL_DATABASE_

Finally you only need to use an action like that to create a new category.
> ./clig -dbhost _POSTGRESQL_ADDRESS_ -dbuser _POSTGRESQL_USERNAME_ -dbpass _POSTGRESQL_PASSWORD_ -dbname _POSTGRESQL_DATABASE_ **-cc -name "Example category" -sort 0**

If you have any questions, please let me know by opening an [Issue](https://github.com/NathanNr/gorum/issues/new).