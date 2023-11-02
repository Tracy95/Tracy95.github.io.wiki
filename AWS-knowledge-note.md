1. Container need inherit ec2 role policy
* node should set hop limit larger than 2
* networkpolicy should open egress ip and port for metadata

The IP address for the metadata service is 169.254.169.254. The metadata service listens on this IP address, and the endpoint for metadata requests is constructed using this address.

