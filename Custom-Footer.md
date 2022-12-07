To create a custom footer you only need to put a `footer.html` file in your Gorum directory (may not /opt/gorum).
> cd _/opt/gorum_ && nano footer.html

Finally restart Gorum.
> systemctl restart gorum

**Tip:** Placeholders are `${users}` for registered users, `${threads}` for threads, `${posts}` for posts.