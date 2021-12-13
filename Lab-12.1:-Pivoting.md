This is my page for Lab 12.1: Pivoting
***

## SSH Port Forward from Pippin to Nancurunir:
* `ssh -N -L 5901:10.0.5.32:22 peregrin.took@10.0.5.25`

## SSH onto AWS Ubuntu Server:
* `ssh -i aws/SEC335PivotPair.pem ubuntu@ec2-3-88-135-245.compute-1.amazonaws.com`

# Configure FoxyProxy:
* On the firefox extension, go to 'options'
* On the 'options' page, go to 'add'
* Name the Proxy and change the type to `SOCKS5`
* Set the proxy address to `127.0.0.1`
* Set the port to `12345`
* Save
