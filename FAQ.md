<details>
<summary>  Why is there no TLS-encryption?</summary>

> To use encryption you need to have CA-Certificates. 
>
> Although it is possible to get them for free via [Let's Encrypt](https://letsencrypt.org/) you need to have a public domain for generating a certificate. So this is not possible for software which is only reachable in you local network. There are ways to generate self-signed certificates but in order for your browser to trust these certificates you have to take [a few extra steps](https://www.youtube.com/watch?v=VH4gXcvkmOY).
>
> Feel free to check out the [TLS branch](https://github.com/dkettner/ticketing-system/tree/feat/tls_encryption) but it is still a work in progress.

</details>

<details>
<summary> I found a bug / have a problem / want a feature.</summary>

> Feel free to report all bugs by creating an issue. 
>
> If they are related to the backend, I will try to fix them as soon as possible. Fixing bugs related to the frontend might take longer because it is only meant to be a proof-of-concept.
>
> Feature requests are also welcome but please check the already planned [upcoming features](Roadmap) before creating a new issue.
</details>

