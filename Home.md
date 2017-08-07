Welcome to the RPMD_Mainz wiki!
=Overview over repositories=

The group's repository is located on GitHub/DCM-Uni-Paderborn. Currently three repositories available to group members  exist. In general these repositories are for code that is used often and where you believe that all group members profit from its existence.

== Python Code Base ==
This is a  repository for various useful python code, hosted  on [https://github.com/DCM-Uni-Paderborn/python-base GitHub] It currently contains the following files:
* Statistic<br> provides simple statistics tools 
** <font color="gold">class<font color="00bbbb"> Statistic<br><font color="black">  aggregate and provide simple statistics over a data set
** <font color="gold">def<font color="00bbbb"> fabricate_from_stat<br><font color="black> generate a Statistic object from average, standard Deviation and sample size
** <font color="gold">def<font  color="#00bbbb"> fabricate_statistic<br><font color="black"> pack a sum its square and sample number into an object

* makeTable<br> convert python lists to LaTeX arrays
** <font color="gold">class<font color="00bbbb"> Linestyles<br><font color="black"> a list of table lining options currently implemented in MakeTex
** <font color="gold">class<font color="00bbbb"> MakeTex<br><font color="black"> object that contains the table information
** <font color="gold">def<font color="00bbbb"> Mk_table_with_errors<br><font color="black">given data and error values, produce a table where all digits are significant and errors given in parentheses

==RPMD Mainz==
the groups own MD code, downloadable from [https://github.com/DCM-Uni-Paderborn GitHub] Source code is currently a bubbling hot mess, so feel free to improve  it

    lets code in python
    def your_stupid():
        return "why did you call this? Idiot!"