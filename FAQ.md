<details>
<summary>  Why do you not use TLS for encryption?</summary>

> To use encryption you need to have CA-Certificates. 
>
> Although it is possible to get them for free via [Let's Encrypt](https://letsencrypt.org/) you need to have a public domain for generating a certificate. So this is not possible for software which is only reachable in you local network. There are ways to generate self-signed certificates but in order for your browser to trust these certificates you have to take [a few extra steps](https://www.youtube.com/watch?v=VH4gXcvkmOY).
>
> Feel free to check out the [TLS branch](https://github.com/dkettner/ticketing-system/tree/feat/tls_encryption) but it is still a work in progress.

</details>

