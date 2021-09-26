## Things to Cover in Demo with DAWE

### Pick a dataset in NAQS - 1m

**NAQS Dataset:**

- Algae is the smallest dataset with many issues (more later)
- Picking algae to show conflicts and resolution

**NSL dataset considerations:**

- Smaller datasets are: algae, fungi and lichen
- Fungi data issues. So, pick algae

**Expectations:**

1. Quick changes for Demo
1. Hackish way to change taxa at NAQS and other sources

### Things to show

**NAQS Changes:** 15m

1. [ ] Go over the dataset - flyby view (maybe use colors to aid)
1. [ ] Merge two seperate taxonomies from top e.g. Kingdom (Eukaryota)
1. [ ] Rename kingdom Eukaryota instead of `Algae`
1. [ ] Move `Ulvophyceae` to right place
1. [ ] Simplified Taxonomy Report on dev1-ag-bie (maybe when the job is running)
1. [ ] Change Source `priority` for NAQS and have a look at taxa
1. [ ] Show how same names with different text are merged. Same taxa with different ids
    - `Aegagropila` and `Aegagropila Kützing, 1843` - Has author
    - `Aegagropila linnaei` and `Aegagropila linnaei Kützing, 1843` - Has author
    - `Cephaleuros` and `Cephaleuros` - Same text name
1. [ ] Synonyms View in TRS
    - Mention `Aegagropila membranacea`
    - [Achnanthes brevipes C.Agardh & Achnanthes adnata Bory](https://dev1-ag-bie.oztaxa.com/species/https://id.biodiversity.org.au/taxon/algae/20215645#names)
    - [Achnanthes coarctata & Achnanthes coarctatum](https://dev1-ag-bie.oztaxa.com/species/https://id.biodiversity.org.au/taxon/algae/20215612#names)
1. [ ] How are Identifiers merged / retained?
1. [ ] What happens to an identifier if it has changed at source by GBIF, CoL or NSL (NSL is special case)
1. [ ] Web Service and Web Service Documentation

**Managed taxa changes:** 20m

1. [ ] Quick look at services features and mapper Ids
    - Treeview subtaxa example [Rhodophyta](https://id.biodiversity.org.au/tree/20220301/20205141)
1. [ ] Create a name - and its dependants
1. [ ] Difference between NSL source and NAQS source (synonym search)
1. [ ] Some Synonym Examples
    - [Ectocarpus siliculosus (Dillwyn) Lyngb.](https://test-id.biodiversity.org.au/name/algae/20008190/api/apni-format)
    - [Conferva siliculosa Dillwyn](https://test-id.biodiversity.org.au/name/algae/20010417/api/apni-format)
1. [ ]Add new taxon to the tree and bring it into TRS
    - Add instance `Xanthidium inchoatum Nordst.` to tree. Push to TRS
    - Add instance `Xanthidium acanthophorum Nordst.` as tax. synonym and push to TRS
1. [ ]Tree Reports
1. [ ]Tree Diff Reports

### Extras

* More Name Examples (just in case)
    - Add species `Acanthococcus acicularis (J.Agardh) J.Agardh` under genus `Acanthococcus Hook.f. & Harv.` 
    - Instance Search String - `id: 20007683 show-instances:`
    - Acanthocodium Suringar `id: 20006043 show-instances:`

### Push Changes Live in NSL

1. Publish the tree
1. Refresh views
1. Pull taxa into TRS

### Things I need

* Admin Controller
* Editor window (Test prior)
* Fix instance links in the db
* SSH to the dev-ag-bie
* Jenkins
* TRS window
* Dataset spreadsheet