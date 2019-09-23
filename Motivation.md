The [Bukkit](//bukkit.org "The Bukkit Project") API is released under the [GNU General Public License](//www.gnu.org/licenses/gpl-3.0.html) (GPL). This means that if you distribute a Bukkit plugin, your plugin has to be [free](//www.gnu.org/philosophy/free-sw.html "free software definition") and [open-source](//opensource.org/osd-annotated "open source definition").

Now, let's say Developer E modifies your plugin. Their modification can only be distributed if it's free and open-source as well. This is a good outcome for a few reasons:

- You have a chance to incorporate any of Developer E's changes into your own version.
- Anyone using Developer E's version can see the source code, allowing them to better understand what their server software is doing.
- It's easy for a third developer to make further modifications to Developer E's version.

However, there's a loophole. Developer E can choose not to distribute their modification at all, only running it on their own server. Then, they are benefiting from their modifications to your software, but the broader population does not have access to their changes. This is the kind of situation that the [GNU Affero General Public License](//www.gnu.org/licenses/agpl-3.0.html) (AGPL) was designed to deal with.

As a plugin developer, you can choose to license your plugin under the GNU AGPL. This license is virtually identical to the GPL, but with one added condition: if people create a modified version, and run their modified version on a server, then the server must offer a way to get the source code to anyone who interacts with the server. Under this license, Developer E would be free to modify your plugin, but if they ran their modified version on a server, then the server would have to provide a link to their source code. You can read more about the AGPL on the [GNU website](//www.gnu.org/licenses/why-affero-gpl.html).

The AGPL is very broad in what it considers &ldquo;modification.&rdquo; For example, rather than directly changing and recompiling your source code, Developer E could modify CraftBukkit or write a separate plugin, and the act of combining server and plugins would be considered a modification. Thus, the AGPL requires source code to be provided for the server and all plugins running on it. (See the [GNU FAQ](//www.gnu.org/licenses/gpl-faq.html#GPLPlugins "GNU GPL FAQ") for more information.) The point is, licensing your plugin under the GNU AGPL could in practice create a hassle for server administrators.

This is where the Source plugin comes in. The Source plugin simply provides an easy way for server administrators to let players know where to find the server's source code. This benefits:

- Players on the server who want to get a better sense of how it works.
- Plugin developers who want to license their plugins under the AGPL or who just want to make their source code more accessible.
- Server administrators who want to use an AGPL-licensed plugin.
