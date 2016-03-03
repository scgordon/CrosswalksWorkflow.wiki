This script creates xsl that can be used to score records and create json with the results. It requires two arguments.
* Argument 1 is the tag element's content for the recommendation components desired (cw:spiral/cw:tag).
* Argument 2 is the cw:dialect/cw:code of the records you wish to assess.
* Eventually it would be good to make this script read AllCrosswalks.xml for the cw:spiral/cw:tag, and write the corresponding cw:spiral/cw:code to the spiralDisplayListString. This will ensure that the Recommendation Tags in this script do not drift from those available in AllCrossWalks.xml, ensuring all options are viable.
