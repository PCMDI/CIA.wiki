# Instructions to upload a new version to conda

* [ ] Make sure `master` branch has the info you need
  * [ ] check `src/write_json.py`
  * [ ] `cp recipe/meta.yaml.in recipe/meta.yaml`
  * [ ] check `recipe/meta.yaml`
     * [ ] check `version` (replace @VERSION@ with appropriate)
     * [ ] check `git_rev` in perfect world should be matching `version`, (replace @UVCDAT_BRANCH@)
     * [ ] change (@BUILD_NUMBER@) usually you want `0` in here.
* [ ] Tag master to match `version` in `recipe/meta.yaml`
* [ ] Go to repo conatiaing cia sources (`cd /git/cia`)
* [ ] Create conda package: `conda build recipe`
* [ ] Upload to conda: `anaconda upload /home/doutriaux1/anaconda2/conda-bld/noarch/cia-0.0.3-0.tar.bz2 -u pcmdi`

# FAQs

* If anaconda upload complains about firewall or such try: `binstar config --set ssl_verify False`