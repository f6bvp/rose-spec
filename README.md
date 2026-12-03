# ROSE packet layer: a descriptive specification

ROSE (RATS Open Systems Environment) is the network layer used by amateur
packet radio switches since the late 1980s, on top of AX.25.
No official specification of it was ever published.

[rose-spec.md](rose-spec.md) describes the ROSE packet layer as its two
implementations behave on the air: the RATS ROSE switch of Thomas A.
Moulton, W2VY, and the ROSE protocol family of the Linux kernel.
It was checked against a 24-hour capture of real traffic.

The same text is also available as a web page:
<https://f6bvp.org/rose-spec.html>

FPAC and other node software use ROSE; their own protocols are not part
of ROSE and are described separately.

Corrections and additions are welcome as issues or pull requests.

Bernard Pidoux, F6BVP

## Building the web page

    tail -n +2 rose-spec.md | pandoc -f markdown -s --template=modele.html \
        --toc --toc-depth=2 -H style.html \
        --metadata title="ROSE packet layer: a descriptive specification" \
        --metadata lang=en -o rose-spec.html

## Licence

This document is licensed under the Creative Commons Attribution 4.0
International licence (CC BY 4.0): see [LICENSE](LICENSE).
