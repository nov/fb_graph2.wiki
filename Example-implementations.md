## Noosfero's `fb_app` and `open_graph` plugins
The Noosfero social network application comes with two plugins (in-app extensions, just like Rails' engines) that publish to Facebook  the activities it generates.

It uses an abstract plugin, called [open_graph](https://github.com/CIRANDAS/noosfero-ecosol/tree/master/plugins/open_graph), to define the stories and its integration with the Noosfero's activities and to provide a generic configuration and publication structure. This might be used in the future to federate Noosfero networks using OpenGraph.

Then it uses `fb_graph2` to authenticate and publish users' actions on the [fb_app](https://github.com/CIRANDAS/noosfero-ecosol/tree/master/plugins/fb_app) plugin.