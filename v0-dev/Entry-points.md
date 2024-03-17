### Important notes
* All points are JSON-safe
* In GET parameters, you can choose data serialization format: JSON, XML, or YAML. Default is JSON.
* `TIMESTAMP` format: string in form `YYYY-mm-dd hh:MM:SS.sss`
* To separate arguments of array type, use dash (elem1-elem2-elem3-...).
* Any parameters other than ones in the request path are optional. For more information, see [here](Parameters.md). 

### Authorization of requests
In POST and GET requests, keys `id` - `INT64` (ID of user requesting a download) and `token` - `STRING` (time token with corresponding requested intentions) are mandatory.

### Access points
The following tables specify arguments, return values and implementation statuses of each access point. Some arguments (like often ID) can be a part of a url (e.g. `accounts/12345678/profile`) and some can be query parameters (e.g. `accounts/12345678/intersections?other=87654321`). They all are described in one column: `Parameters`.

# Account operations
<table>
    <tr>
        <td>Path</td>
        <td>Returns</td>
        <td>Parameters</td>
        <td>Current version and last applied commit</td>
    </tr>
    <tr>
        <td><code>accounts</code>/<code><code>INT64</code>:user</code></td>
        <td>All available data for requesting user.</td>
        <td><code>user</code>: ID of requested user</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td><code>accounts</code>/<code><code>INT64</code>:user</code>/<code>profile</code></td>
        <td>All available data about profile of requested user</td>
        <td><code>user</code>: ID of requested user</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td><code>accounts</code>/<code><code>INT64</code>:user</code>/<code>intersections</code></td>
        <td>All channels where both users are present</td>
        <td><code>user</code>: ID of requested user<br><code>other</code>: ID of a target user of intersection</td>
        <td><b>Not implemented</b></td>
    </tr>
</table>

# Channels operations
<table>
    <tr>
        <td align="center" rowspan="2">Path</td>
        <td align="center" rowspan="2">HTTP method</td>
        <td align="center" rowspan="2">Is administration</td>
        <td align="center" rowspan="2">Need authorization</td>
        <td align="center" rowspan="2">Returns on success</td>
        <td align="center" colspan="2">Parameters (GET or declaration on URL)</td>
        <td align="center" rowspan="2">POST form</td>
    </tr>
    <tr>
        <td align="center">Required</td>
        <td align="center">Optional</td>
    </tr>
    <tr>
        <td rowspan="3"><code>channel</code>/<code>invitation</code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">False</td>
        <td>Meta information about the channel available via this invitation link</td>
        <td>
            <ul>
                <li><code>uri</code> <code>STRING</code>: code of the invitation link</li>
            </ul>
        </td>
        <td>
            <ul>
                <li><code>meta</code> <code>BOOLEAN</code>: if true, it returns only channel ID</li>
            </ul>
        </td>
        <td align="center">-</td>
    </tr>
    <tr>
        <td align="center">POST</td>
        <td align="center">Need permission</td>
        <td align="center">Need permission</td>
        <td>Link-invitation to the channel and information about it</td>
        <td>
            <ul>
                <li><code>channel</code> <code>INT64</code>: channel ID to which you need to make an invitation link</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>expires</code> <code>TIMESTAMP</code>: timestamp when the link expires</li>
                <li><code>max-uses</code> <code>INT16</code>: maximum number of entries</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td align="center">DELETE</td>
        <td align="center">Owner<br>or need permission</td>
        <td align="center">True</td>
        <td>Meta information about the channel available via this invitation link</td>
        <td>
            <ul>
                <li><code>uri</code> <code>STRING</code>: code of the invitation link</li>
            </ul>
        </td>
        <td align="center">-</td>
        <td>
            <ul>
                <li><code>reason</code> <code>STRING</code>: reason for deleting the invitation link</li>
            </ul>
        </td>
    </tr>
    <tr>
        <td><code>channel</code>/<code><<code>INT64</code>id></code></td>
        <td align="center">GET</td>
        <td align="center">False</td>
        <td align="center">Need permission</td>
        <td>Meta information about the channel and information about the user's status in the channel</td>
        <td></td>
    </tr>
    <tr>
        <td>channel/&lt;`INT64`:channel&gt;/message</td>
        <td></td>
        <td>False</td>
        <td>All user permissions in specified channel</td>
        <td>`channel`: ID of requested channel</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td>channel/&lt;`INT64`:channel&gt;/messages/history</td>
        <td></td>
        <td>False</td>
        <td>Specified (older) versions of requested messages</td>
        <td>* `channel`: ID of requested channel&lt;br&gt; * `message` - `TIMESTAMP`: id of requested message&lt;br&gt; * `start` - `TIMESTAMP`: oldest message time&lt;br&gt; * `end` - `TIMESTAMP`: most recent message time&lt;br&gt; * `limit` - `INT8`: amount of requested messages</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td>channel/&lt;`INT64`:channel&gt;/messages/edited</td>
        <td></td>
        <td>True</td>
        <td>Deleted messages in requested channel</td>
        <td>* `channel`: ID of requested channel&lt;br&gt; * `message` - `TIMESTAMP`: id of requested message&lt;br&gt; * `start` - `TIMESTAMP`: oldest message time&lt;br&gt; * `end` - `TIMESTAMP`: most recent message time&lt;br&gt; * `limit` - `INT8`: count of requested messages</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td>channel/&lt;`INT64`:channel&gt;/messages/deleted</td>
        <td></td>
        <td>True</td>
        <td>User rights settings in requested channel</td>
        <td>* `channel`: ID of requested channel&lt;br&gt; * `user`: ID of requested user&lt;br&gt; *  `role`: ID of requested role</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td>channel/&lt;`INT64`:channel&gt;/permissions</td>
        <td></td>
        <td></td>
        <td>Statistics of requested channel</td>
        <td>* `channel`: ID of requested channel&lt;br&gt; 8* `group` - `STRING[]`: statistics selection keys&lt;br&gt; * `order` - `STRING[]`: filtering for selection</td>
        <td>**Not implemented**</td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>


urlpatterns = [0
    path('channel/', include([
        path('by/', include([
            path('invitation', handlers.Channels.Invitations.verify_uri),
            path('id/<int:channel>', include([
                path('', handlers.Channels.Meta.get_meta),
                path('/message', include([
                    path('', passer),
                    path('/<int:message>', passer)
                ])),
                path('/messages/', include([
                    path('history', handlers.Channels.Messages.History.messages),
                    path('edited', passer),
                    path('deleted', passer)
                ])),
            ])),
        ])),
        path('search', passer)
    ])),
    path('user/', include([
        path('@me', include([
            path('/channels', handlers.Channels.Users.get_self_presence_list)
        ])),
        path('@<int:account>', passer)
    ]))
]