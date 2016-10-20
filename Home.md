<?php
       
$D=1;
$AMin=100;

$InitialPoints=array(array(3,2),array(3,-1),array(1,-2),array(-3,-1),array(-1,3));

$InitialLines=BuildLines($InitialPoints);

$cg=CalculatePseudoCenterOfGravity($InitialPoints);

$angles=CalculateAngles($InitialPoints);
PrintAngles($angles);

$linesWithoutSmallAngles=BuildParallelLines($InitialLines,$cg,$D);
$lines=AddLineWhenSmallAngles($InitialPoints,$linesWithoutSmallAngles,$angles,$AMin,$D);
$points=ReturnPointsFromLinesCrossing($lines);

PrintPoints($points);

function BuildLines($m)
{
    for ($i = 0; $i < count($m); $i++)
    {
        $j=($i+1)%count($m);
    
        if($m[$j][0]-$m[$i][0]==0)
        {
            $a=10000;
        }
        else
        {
            $a=($m[$j][1]-$m[$i][1])/($m[$j][0]-$m[$i][0]);
        }
    
        $b=$m[$i][1]-$a*$m[$i][0];
    
        $res[]=array($a,$b);
    }
    return $res;
}

function CalculatePseudoCenterOfGravity($m)
{
    $x=0.0;
    $y=0.0;

    foreach($m as list($value1,$value2))
    {
    $x+= $value1;
    $y=$y+$value2;
    }

    $cg = array($x/count($m),$y/count($m));
    
    return $cg;
}

function CalculateAngles($m)
{
    for ($i = 0; $i < count($m); $i++)
    {
        $j=($i+1)%count($m);
        $k=($i+2)%count($m);
    
        $p12=sqrt(($m[$j][0]-$m[$i][0])**2+($m[$j][1]-$m[$i][1])**2);
        $p13=sqrt(($m[$j][0]-$m[$k][0])**2+($m[$j][1]-$m[$k][1])**2);
        $p23=sqrt(($m[$i][0]-$m[$k][0])**2+($m[$i][1]-$m[$k][1])**2);
    
        $angles[]=acos(($p12**2 + $p13**2 - $p23**2) / (2 * $p12 * $p13))*57.29;
    }   
    return $angles;
}

function PrintAngles($angles)
{
    foreach ($angles as $a)
    {
    echo $a."\n";
    }
}

function BuildParallelLines($res,$cg,$D)
{
    for ($i = 0; $i < count($res); $i++)
    {
    $a=array($res[$i][0],$res[$i][1]+$D/(cos(atan($res[$i][0]))));
    $b=array($res[$i][0],$res[$i][1]-$D/(cos(atan($res[$i][0]))));
    
    $da=abs($a[0]*$cg[0]-$cg[1]+$a[1]); // /sqrt($a[0]**2+1)
    $db=abs($b[0]*$cg[0]-$cg[1]+$b[1]); // /sqrt($b[0]**2+1)
    
    if($da>=$db){$result[]=$a;}else{$result[]=$b;}
    }
    return $result;
}

function AddLineWhenSmallAngles($points,$droites,$angles,$AMin,$D)
{
    for ($i = 0; $i < count($points); $i++)
    {
        $j=($i+1)%count($points);
        
        $result[]=$droites[$i];
        
        if($angles[$i]<$AMin)
        {
            $x=-($droites[$j][1]-$droites[$i][1])/($droites[$j][0]-$droites[$i][0]);
            
            $y=$droites[$i][0]*$x+$droites[$i][1];
           
            $dd=sqrt(($points[$j][0]-$x)**2+($points[$j][1]-$y)**2);
            
            $dx=$D/$dd*($x-$points[$j][0]);
            $dy=$D/$dd*($y-$points[$j][1]);
            
            $px=$points[$j][0]+$dx;
            $py=$points[$j][1]+$dy;
            
            $dva=-($px-$x)/($py-$y);
            $dvb=$py-$dva*$px;
            
            $result[]=array($dva,$dvb);
        }
    }
    
    return $result;
}


function ReturnPointsFromLinesCrossing($res)
{
    for ($i = 0; $i < count($res); $i++)
    {
        $j=($i+1)%count($res);
        
        $x=-($res[$j][1]-$res[$i][1])/($res[$j][0]-$res[$i][0]);
        $y=$x*$res[$i][0]+$res[$i][1];
        
        $result[]=array($x,$y);
    }
    return $result;
}

function PrintPoints($points)
{
    foreach ($points as $res)
    {
     echo $res[0].";".$res[1]."\n";
     //echo -1%4 ;
    }
}

