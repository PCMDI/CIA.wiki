# Instructions to upload a new version to conda

* [ ] Go to repo containing cia sources (`cd /git/cia`)
* [ ] Make sure `master` branch has the info you need
  * [ ] check `src/write_json.py`
  * [ ] `cp recipe/meta.yaml.in recipe/meta.yaml`
  * [ ] check `recipe/meta.yaml`
     * [ ] check `version` (replace `@VERSION@`), e.g. `version: 0.0.3`
     * [ ] check `git_rev` in perfect world should be matching `version`, (replace `@UVCDAT_BRANCH@`), `git_rev` is the git commit or tag point you want to build from.
     * [ ] change (`@BUILD_NUMBER@`) usually you want `0` in here.
* [ ] Tag master to match `version` in `recipe/meta.yaml`
     * `git tag -a 0.0.3`
     * `git push --tags`
* [ ] Create conda package: `conda build recipe`

* [ ]  conda config --set ssl_verify false # (if needed to bypass firewall)
* [ ]  binstar config --set ssl_verify False  # (if needed to bypass firewall)

* [ ] Upload to conda: `anaconda upload /home/doutriaux1/anaconda2/conda-bld/noarch/cia-0.0.3-0.tar.bz2 -u pcmdi`

# FAQs

* If anaconda upload complains about firewall or such try: `binstar config --set ssl_verify False`