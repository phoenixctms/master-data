Phoenix CTMS
=====

This repository is a supplemental part of the Phoenix CTMS platform, see [https://github.com/phoenixctms/ctsms](https://github.com/phoenixctms/ctsms).

## Master data

The reference data of a Phoenix CTMS database: permissions, search criteria, file types, countries, streets, medical codes and more.

[install-debian](https://github.com/phoenixctms/install-debian) downloads it to `/ctsms/master_data`. A new installation imports all files below. An upgrade imports only the permissions, the search criteria and the file types of eCRF/inquiry file fields (`-imifv`).

| File | Content | `dbtool.sh` option |
|------|---------|--------------------|
| `permission_definitions.csv` | Which permission profiles may call which service methods | `-ipd` |
| `criterion_property_definitions.csv` | Properties and operators offered in searches | `-icp` |
| `mime.types` | Allowed file types | one per module, see below |
| `titles.csv` | Academic titles | `-it` |
| `countries.txt` | Countries | `-ic` |
| `streetnames.csv` | Zip codes and streets (Austria) | `-iz`, `-is` |
| `kiverzeichnis_gesamt_de_*.csv` | Austrian banks | `-ib` |
| `icd10gm2012syst_claml_*.xml` | ICD-10-GM 2012 diagnosis codes | `-iis` |
| `icd10gm2012_alphaid_*.txt` | Alpha-ID 2012 diagnosis terms | `-iai` |
| `ops2012syst_claml_*.xml` | OPS 2012 procedure codes | `-ios` |
| `ops2011alpha_*.txt` | OPS 2011 procedure terms | `-ioc` |
| `asp_register_*.xls` | Austrian register of medicinal products | `-ia` |

`mime.types` is imported once per module: `-imi` inventory, `-ims` staff, `-imc` course, `-imt` trial, `-imp` proband, `-immm` mass mail, `-imifi` input field image, `-imifv` input field file, `-imsi` staff image, `-impi` proband image, `-imjf` job file, `-imcc` course certificate.

Not imported by default: `uszips.csv` and `uscountries.txt` (US addresses).

## Changing permissions or search criteria

`permission_definitions` and `criterion_property_definitions` exist as `.csv` and `.xlsx`. Only the `.csv` is imported, the `.xlsx` is for editing: **always update both**.

To load your changes on a running server:

```bash
sudo -u ctsms /ctsms/dbtool.sh -ipd /ctsms/master_data/permission_definitions.csv
sudo -u ctsms /ctsms/dbtool.sh -icp /ctsms/master_data/criterion_property_definitions.csv
/ctsms/clearcache.sh
```

For the other files, copy the command from [init_database.sh](https://github.com/phoenixctms/config-default/blob/master/install/init_database.sh). Some need more options, such as the file encoding.
