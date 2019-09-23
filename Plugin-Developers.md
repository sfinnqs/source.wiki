If you're a plugin developer, there are two main reasons to make your plugin Source-compatible.

1. You want to license your plugin under the [GNU AGPL](//www.gnu.org/licenses/agpl-3.0.html "GNU Affero General Public License"), requiring all servers to offer source code to their players.
2. You do not wish to license your plugin under the AGPL, but you want to make it easier for server administrators to install AGPL-licensed plugins with yours.

Case 2 exists because if one plugin on a server is AGPL-licensed, then the server must offer players the source code of all plugins on the server. If you make your plugin Source-compatible, then server administrators don't have to track down your source code and manually enter it.