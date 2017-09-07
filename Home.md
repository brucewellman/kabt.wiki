
<!--Template code created for the MSOE Center for BioMolecular Modeling - Copyright.

 --> 

<html>

<head>

<title>3D Printers in the Biology Classroom</title>
<meta http-equiv="Content-Type" content="text/html; charset=UTF-8" />
<script type="text/javascript" src="http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/JS/jquery.min.js"></script>
<script type="text/javascript" src="http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/jmol/Jmol.js"></script>
<script type="text/javascript" src="http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/jmol/JSmol.min.js"></script>
<script type="text/javascript" src="http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/JS/exportedScript_verticalHeaderColumn.js"></script>

<style type="text/css"> 
#headerMain{ 
 background-color:#000085; 
color:#ffffff; 
 }
 
 #contentsTitle{ 
 background-color:#000000; 
color:#ffffff; 
 }
 
 #contributorsTitle{ 
 background-color:#000000; 
color:#ffffff; 
 }
 
 #tutorialTitle{ 
 background-color:#000000; 
color:#ffffff; 
 }
 
 #jmolTitle{ 
 background-color:#000000; 
color:#ffffff; 
 }
 
 h1{ 
 background-color:#000085; 
color:#ffffff; 
 }
 
 h2{ 
 border-bottom:2px solid #000000; 
 } 

 
 .image{ 
  border:1px solid #000000; 
 } 

 
 .video{ 
 border:1px solid #000000; 
 } 

</style> 

<link rel="stylesheet" type="text/css" href="http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/CSS/exportedStyle.css" />

</head>


<body>


<div id="bodyBackground">
</div>


<div id="headerMain">
<div id="headerInner">

<div id="headerCBMLogo">
<img src="http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/images/contentImages/cbmTransparent.png" alt="MSOE Center for BioMolecular Modeling" />
</div>

<div id="headerGuestLogo">
<img src="http://www.kabt.org/wp-content/uploads/2017/02/KABT.jpg" alt="Error: organization logo URL incorrect" />
</div>

<div id="headerTitle">
3D Printers in the Biology Classroom
</div>

</div>
</div>

<div id="contentMain">

<div id="leftSidePannel">

<div id="contents">
<div id="contentsTitle" class="title">
 Contents 
</div>
<div id="contentsContent">

 <a href="#anchor1" class="contentTitleLink">Loading Molecules Into Jmol</a><br /> 

 <a href="#anchor2" class="contentSubtitleLink">Loading Simple Molecules</a><br /> 

 <a href="#anchor4" class="contentSubtitleLink">Loading More Complex Molecules</a><br /> 

 <a href="#anchor8" class="contentSubtitleLink">An Alternative Method of Loading Molecules</a><br /> 

 <a href="#anchor12" class="contentTitleLink">Modifying Your Jmol Molecule to Maximize the Chances of 3D Printing Success</a><br /> 

 <a href="#anchor14" class="contentSubtitleLink">Preparing Small, Simple Molecules</a><br /> 

 <a href="#anchor16" class="contentSubtitleLink">Preparing Complex Molecules</a><br /> 

 <a href="#anchor21" class="contentTitleLink">Exporting Your Molecule for 3D Printing</a><br /> 

</div>
</div>

<div id="contributors">
<div id="contributorsTitle" class="title">
 Contributors 
 </div><div id="contributorsContent">Andrew Taylor

<div id="contributorSpacer"></div>

<p style="text-align:center;">This Jmol tutorial was created using the Jmol Tutorial Creator from the MSOE Center for BioMolecular Modeling.</p> 
 <div id="creatorVersion">version 1.0</div> 
</div>
</div>

</div>

<div id="tutorial">
<div id="tutorialTitle" class="title">
 Tutorial 
</div>
<div id="tutorialContent">


 <p>Prior to completing any of the steps below, please right click on the Jmol window to the right, and select 'Console.'</p> 


 <a name="anchor1"></a> 
 <h1>Loading Molecules Into Jmol</h1> 


 <a name="anchor2"></a> 
 <h2>Loading Simple Molecules</h2> 


 <p>Jmol possesses the ability to display a wide variety of simple molecules in three dimensions. Try loading a simple molecule, like glucose, by inserting the following command into Jmol; <span style='color:#43c34f'>load$glucose</span>. If this fails, double check your syntax and spelling, and then try again. <br /><br />Please note that the simple molecules added in this manner will likely work best for most desktop 3D printers. With the right modifications, however, some printers can handle much more complex molecules.</p> 


 <a name="anchor4"></a> 
 <h2>Loading More Complex Molecules</h2> 


 <p>Jmol can also help you prepare these more complex molecules. To load these molecules into Jmol, however, you will need to follow a slightly modified process. This process requires you to find a .pdb file for the molecule you wish to manipulate. This can be done by visiting the following website and searching for your desired macromolecule: https://www.rcsb.org/. Once you have found the protein you would like, copy the four letter sequence by which it is labeled, and insert the following command into Jmol: <span style='color:#43c34f'>load=<i>four letter sequence of molecule</i></span>.</p> 


 <img class="image" src="https://imgur.com/r4xwOoG" alt="Error:image not available. Check image URL to correct the problem." /> 
 <div class="imageCaption">Protein Data Bank entry for hemoglobin</div> 


 <p>For example, one of the PDB entries for hemoglobin has the four letter code of 1BUW. In order to view this molecule in Jmol, enter the command '<span style='color:#43c34f'>load=1BUW</span>' into Jmol.</p> 


 <a name="anchor8"></a> 
 <h2>An Alternative Method of Loading Molecules</h2> 


 <p>One final method you can use to get Jmol to display a molecule is to utilize the molecules SMILES code. SMILES is a notation which describes the three dimensional structure of a given molecule. To get Jmol to display a molecule based on the SMILES code, you first need to find the molecules unique code. The easiest way to do this is to look at the information box found on the molecules Wikipedia page.</p> 


 <img class="image" src="https://imgur.com/kB6j7Rw" alt="Error:image not available. Check image URL to correct the problem." /> 
 <div class="imageCaption">SMILES notation for glucose</div> 


 <p>Once you have done this, copy the SMILES code, and insert it into Jmol console editor using the following command: <span style='color:#43c34f'>load$<i>smilescode</i></span>. </p> 


 <a name="anchor12"></a> 
 <h1>Modifying Your Jmol Molecule to Maximize the Chances of 3D Printing Success</h1> 


 <p>The initial view of the molecule loaded into Jmol will require some modification prior to 3D printing. The extent of this modification will vary somewhat based on the complexity of your molecule, and any considerations you have in regards to the story you wish to tell.</p> 


 <a name="anchor14"></a> 
 <h2>Preparing Small, Simple Molecules</h2> 


 <p>If you are working with a relatively simple molecule, the following commands will likely suffice as the suggested modifications.<br /><br />XXXXX<br />XXXXX<br />XXXXX</p> 


 <a name="anchor16"></a> 
 <h2>Preparing Complex Molecules</h2> 


 <p>More complex molecules, such as the majority of proteins, will likely not print well with the above commands. Additionally, the majority of desktop 3D printers will struggle to print more complex molecules because the molecules have a significant amount of 'empty' space that requires support filling when 3D printing. If you wish to test your skill, in addition to the power of your 3D printer, however, then I recommend you start by strongly considering the story you wish the model to tell. </p> 


 <p>Many proteins tell an interesting story based simply on their backbone structure. If you wish to do this, use the following command sequence:<br /><span style='color:#43c34f'>backbone only<br />backbone 3.0<br />calculate struts<br />struts 2.0<br />calculate hbonds
hbonds 2.0
</span></p> 


 <p>If instead you wish to print a molecule in space fill format, then the command sequence below should work well.<br /><span style='color:#43c34f'>spacefill only<br />spacefill 3.0<br />calculate struts<br />struts 2.0<br />calculate hbonds
hbonds 2.0</span></p> 


 <p>Notice that these larger proteins will likely also require additional support in the form of 'struts' for long term stability. This command was added was added using the following command sequence: <span style='color:#43c34f'>calculate struts; struts 2.0</span>.<br /><br />Finally, you can get really crazy and build a model that tells the exact story you want to share. This will likely take a fair bit of problem solving and frustration, especially at first. Use the resources available at the link below to help you struggle productively, and don't be afraid to contact me at amtaylor@olatheschools.org. <br /><br />Resource: http://cbm.msoe.edu/teacherWorkshops/printResources/ </p> 


 <a name="anchor21"></a> 
 <h1>Exporting Your Molecule for 3D Printing</h1> 


 <p>Once you have designed the molecule to the suggested, or your preferred, specifications, you can use Jmol to export an .stl file. In order to do this, right click on the Jmol window, select 'File' -> 'Export' -> 'Export STL 3D Model.' You will eventually load this .stl file into a splicing program, such as Cura, to prepare the print. </p> 

</div>
</div>

<div id="jmol">

<div id="jmolTitle" class="title">
 Jmol 
</div>

<div id="jmolApplet">
<script language="JavaScript" type="text/javascript">

 var Info = { 
 addSelectionOptions: false, 
 debug: false, 
 j2sPath: "http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/jmol/j2s", 
 readyFunction: null, 
 script: "load http://www.pdb.org/pdb/files/1I3O.pdb; set frank off; set defaultColors rasmol;color background [255, 255, 255];select all; backbone off; wireframe off; spacefill off; cartoon off;", 
 serverURL: "http://cbm.msoe.edu/markMyweb/jmolCreatorStonyBrook/jmol/php/jsmol.php", 
 src: null, 
 use: "HTML5", 
 height:"100%", 
 width:"100%" 
 }; 

 Jmol.getApplet("myJmol", Info); 

 </script></div>

</div>

</body>

<!-- startVariables 

currentStep="4"
htmlString=""
layoutOrientation="vertical"
layoutHeader="true"
layoutCBMLogo="true"
layoutSchoolLogo="true"
layoutTitle="true"
layoutConsole="false"
layoutContent="true"
layoutContributors="true"

color1="#000085"
color1TextWhite="true"
color2="#000000"
color2TextWhite="true"
color3="#ffffff"
projectTitleValue="3D Printers in the Biology Classroom"
schoolURLValue="http://www.kabt.org/wp-content/uploads/2017/02/KABT.jpg"
contributorsValue="Andrew Taylor"

allObjects[0][0]="paragraph"
allObjects[0][1]="Prior to completing any of the steps below, please right click on the Jmol window to the right, and select 'Console.'"
allObjects[1][0]="title"
allObjects[1][1]="Loading Molecules Into Jmol"
allObjects[2][0]="subtitle"
allObjects[2][1]="Loading Simple Molecules"
allObjects[3][0]="paragraph"
allObjects[3][1]="Jmol possesses the ability to display a wide variety of simple molecules in three dimensions. Try loading a simple molecule, like glucose, by inserting the following command into Jmol; <span style='color:#43c34f'>load$glucose</span>. If this fails, double check your syntax and spelling, and then try again. <br /><br />Please note that the simple molecules added in this manner will likely work best for most desktop 3D printers. With the right modifications, however, some printers can handle much more complex molecules."
allObjects[4][0]="subtitle"
allObjects[4][1]="Loading More Complex Molecules"
allObjects[5][0]="paragraph"
allObjects[5][1]="Jmol can also help you prepare these more complex molecules. To load these molecules into Jmol, however, you will need to follow a slightly modified process. This process requires you to find a .pdb file for the molecule you wish to manipulate. This can be done by visiting the following website and searching for your desired macromolecule: https://www.rcsb.org/. Once you have found the protein you would like, copy the four letter sequence by which it is labeled, and insert the following command into Jmol: <span style='color:#43c34f'>load=<i>four letter sequence of molecule</i></span>."
allObjects[6][0]="image"
allObjects[6][1]="https://imgur.com/r4xwOoG"
allObjects[6][2]="Protein Data Bank entry for hemoglobin"
allObjects[7][0]="paragraph"
allObjects[7][1]="For example, one of the PDB entries for hemoglobin has the four letter code of 1BUW. In order to view this molecule in Jmol, enter the command '<span style='color:#43c34f'>load=1BUW</span>' into Jmol."
allObjects[8][0]="subtitle"
allObjects[8][1]="An Alternative Method of Loading Molecules"
allObjects[9][0]="paragraph"
allObjects[9][1]="One final method you can use to get Jmol to display a molecule is to utilize the molecules SMILES code. SMILES is a notation which describes the three dimensional structure of a given molecule. To get Jmol to display a molecule based on the SMILES code, you first need to find the molecules unique code. The easiest way to do this is to look at the information box found on the molecules Wikipedia page."
allObjects[10][0]="image"
allObjects[10][1]="https://imgur.com/kB6j7Rw"
allObjects[10][2]="SMILES notation for glucose"
allObjects[11][0]="paragraph"
allObjects[11][1]="Once you have done this, copy the SMILES code, and insert it into Jmol console editor using the following command: <span style='color:#43c34f'>load$<i>smilescode</i></span>. "
allObjects[12][0]="title"
allObjects[12][1]="Modifying Your Jmol Molecule to Maximize the Chances of 3D Printing Success"
allObjects[13][0]="paragraph"
allObjects[13][1]="The initial view of the molecule loaded into Jmol will require some modification prior to 3D printing. The extent of this modification will vary somewhat based on the complexity of your molecule, and any considerations you have in regards to the story you wish to tell."
allObjects[14][0]="subtitle"
allObjects[14][1]="Preparing Small, Simple Molecules"
allObjects[15][0]="paragraph"
allObjects[15][1]="If you are working with a relatively simple molecule, the following commands will likely suffice as the suggested modifications.<br /><br />XXXXX<br />XXXXX<br />XXXXX"
allObjects[16][0]="subtitle"
allObjects[16][1]="Preparing Complex Molecules"
allObjects[17][0]="paragraph"
allObjects[17][1]="More complex molecules, such as the majority of proteins, will likely not print well with the above commands. Additionally, the majority of desktop 3D printers will struggle to print more complex molecules because the molecules have a significant amount of 'empty' space that requires support filling when 3D printing. If you wish to test your skill, in addition to the power of your 3D printer, however, then I recommend you start by strongly considering the story you wish the model to tell. "
allObjects[18][0]="paragraph"
allObjects[18][1]="Many proteins tell an interesting story based simply on their backbone structure. If you wish to do this, use the following command sequence:<br /><span style='color:#43c34f'>backbone only<br />backbone 3.0<br />calculate struts<br />struts 2.0<br />calculate hbonds
hbonds 2.0
</span>"
allObjects[19][0]="paragraph"
allObjects[19][1]="If instead you wish to print a molecule in space fill format, then the command sequence below should work well.<br /><span style='color:#43c34f'>spacefill only<br />spacefill 3.0<br />calculate struts<br />struts 2.0<br />calculate hbonds
hbonds 2.0</span>"
allObjects[20][0]="paragraph"
allObjects[20][1]="Notice that these larger proteins will likely also require additional support in the form of 'struts' for long term stability. This command was added was added using the following command sequence: <span style='color:#43c34f'>calculate struts; struts 2.0</span>.<br /><br />Finally, you can get really crazy and build a model that tells the exact story you want to share. This will likely take a fair bit of problem solving and frustration, especially at first. Use the resources available at the link below to help you struggle productively, and don't be afraid to contact me at amtaylor@olatheschools.org. <br /><br />Resource: http://cbm.msoe.edu/teacherWorkshops/printResources/ "
allObjects[21][0]="title"
allObjects[21][1]="Exporting Your Molecule for 3D Printing"
allObjects[22][0]="paragraph"
allObjects[22][1]="Once you have designed the molecule to the suggested, or your preferred, specifications, you can use Jmol to export an .stl file. In order to do this, right click on the Jmol window, select 'File' -> 'Export' -> 'Export STL 3D Model.' You will eventually load this .stl file into a splicing program, such as Cura, to prepare the print. "
allObjects[23][0]="ending"


 endVariables --> 
 
 </html>

