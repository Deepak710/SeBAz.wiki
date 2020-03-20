# Options available in SeBAz

This page explains the arguments that SeBAz supports

## -h, --help
Shows the help message and exit

`./SeBAz -h`

`./SeBAz --help`

## -i, --include
List recommendations to be **INCLUDED** in score (Whitelist). By default, **ALL** recommendations of the given distribution are tested (Look [below](https://github.com/Deepak710/SeBAz/wiki/Options-available-in-SeBAz#-d---descript "") for instructions on how to set distro). If you want to include recommendations, separate them using a space

`sudo ./SeBAz -i 1.* 2.1.*`

`sudo ./SeBAz --include 1.* 2.1.*`

> This will only test the Initial Setup and inetd Services controls

## -e, --exclude
List recommendations to be **EXCLUDED** in score (Blacklist). By default **NONE** of the recommendations will be excluded. If you want to exclude recommendations, separate them using a space

`sudo ./SeBAz -e 3.* 4.2*`

`sudo ./SeBAz --exclude 3.* 4.2*`

> This will skip scoring of Network Parameters and logging

## -l, --level
Use this option to select Profile Applicability ( Level 1 / Level 2 ). By default, **both** Level 1 *AND* Level 2 are scored

`sudo ./SeBAz -l 1`

`sudo ./SeBAz --level 1`

> Only Level 1 recommendations will be scored

`sudo ./SeBAz -l 2`

`sudo ./SeBAz --level 2`

> Only Level 2 recommendations will be scored

## -s, --score
Use this option to choose whether to test just Scored controls [or] just Not Scored controls. By default **both** Scored **and** Not Scored are tested

`sudo ./SeBAz -s 0`

`sudo ./SeBAz --score 0`

> Only Not Scored recommendations are tested

`sudo ./SeBAz -s 1`

`sudo ./SeBAz --score 1`

> Only Scored recommendations will be tested

## -p, --platform
Use this option to choose to test Servers [or] Workstations. By default, **both** Servers **and** Workstations are tested

`sudo ./SeBAz -p server`

`sudo ./SeBAz --platform server`

> Only recommendations of servers are checked

`sudo ./SeBAz -p workstation`

`sudo ./SeBAz --platform workstation`

> Only check workstation recommendations

## -a, --auditor
Use this option to mention the name of the Auditor performing the benchmark. This is stored in the CSV and is displayed on the front page of the report. By default, the auditor's name is taken as **`None`**

`sudo ./SeBAz -a Brian`

`sudo ./SeBAz --auditor Brian`

## -o, --org
Use this option to set the name of the Organization being audited. This is used to name the audit report file as **ORG**-sysid.SeBAz. By default organization name is taken as: **`None`**

`sudo ./SeBAz -o DMB`

`sudo ./SeBAz --org DMB`

> Resultant binary file would be **DMB**-None.SeBAz

## -u, --unique
Use this option to uniquely identify the system in the org. This is used to name the audit report file as org-**SYSID**.SeBAz. By default system ID is taken as: **`None`**

`sudo ./SeBAz -u 710`

`sudo ./SeBAz --unique 710`

> Resultant binary file would be None-**710**.SeBAz
  
## -d, --descript
Use this option to record any auditor notes for future reference

`sudo ./SeBAz -d This is a sample description`

```
sudo ./SeBAz -d 'This is an example of how to store 
A description on multiple lines'
```

## --dist
Use this option to specify distribution of auditing system if known. By default tests of the distribution **independent** CIS Benchmarks are done. Possible options are

* cen - CentOS
* deb - Debian
* fed - Fedora
* red - RedHat
* sus - SUSE
* ubu - Ubuntu

`sudo ./SeBAz --dist deb`
  
## -r, --report
Use this option to generate org-sysid.pdf report(s) from *modified* SeBAz.csv file(s)

`./SeBAz -r "None-None"`

`./SeBAz --report "None-None"`

> .SeBAz.csv will be taken implicitly. **DO NOT SPECIFY**

`./SeBAz -r "~/csvs/*"`

`./SeBAz --report "~/csvs/*"`

> all *.SeBAz.csv file(s) in folder called "csvs" will be converted into the respective reports

## --exp
Use this option to explain a control based on recommendation number. Use in conjuncture with [--dist](https://github.com/Deepak710/SeBAz/wiki/Options-available-in-SeBAz#-d---descript "") to view the explanation of that distribution

`./SeBAz --exp 4.1`

## -v, --verbose
Display each score and it's pass [or] fail status on the terminal

`sudo ./SeBAz -v`

`sudo ./SeBAz --verbose`
  
## -V, --version
Display tool version and exit

`./SeBAz -V`

`./SeBAz --version`
