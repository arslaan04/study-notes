# Images and containers
 
**What it is:** An image is a read-only package of everything an app needs
(OS base, runtime, dependencies, code). A container is a running instance of
an image, with a thin writable layer on top. Image = class, container = object;
one image can run as many containers.

**Why it exists:** Every developer (Mac, Windows, Linux), CI and production run
the exact same image, so versions and dependencies match everywhere and
"works on my machine" goes away.

**Commands:**
- `docker pull php:8.4-fpm`: download an image
- `docker run -d --name app php:8.4-fpm`: start a container from it
- `docker ps` / `docker ps -a`: running / all containers
- `docker images`: list local images
- `docker stop app && docker rm app`: stop and remove the container

**Gotcha:** A container is a process, not a VM. It shares the host kernel, so
it starts in about a second. Anything written inside it is lost when it is removed,
unless it's in a volume (next note).

**Interview line:** An image is the immutable blueprint, a container is a
running, isolated process created from it, and because the same image runs
from my laptop to production, environments can't drift.

To practise it, run the commands with php:8.4-fpm: pull, run, ps, stop, remove. Then commit and push the note.