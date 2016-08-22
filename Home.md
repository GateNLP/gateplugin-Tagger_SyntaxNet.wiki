# GATE Plugin Tagger_SyntaxNet

This plugin provides the PR [[Tagger_SyntaxNet]] for tagging GATE documents using a SyntaxNet running on Tensorflow Serving. The PR is a client that connects to the server, sends the text of the document (or spans from the document) to the server, gets back the token data from the server and creates annotations based on that token data.

More information:
* [[Tagger_SyntaxNet]] How to use the PR
* [[InstallSyntaxNetServer]] How to set up the SyntaxNet server
