DECLARE @str varchar(2500) = ' DBCC SHRINKDATABASE( ' + db_name() + ' ) '
DECLARE @toDate DATETIME = DATEADD(DAY, -7 * 18, GETDATE())

UPDATE 
	orders 
SET 
	deleted = GETDATE()
FROM
	orders o INNER JOIN
	orderdiraction od ON o.idorder = od.idorder AND od.iddiraction = 3 AND od.factdate IS NULL AND od.deleted IS NULL
WHERE
	o.deleted IS NULL AND
	o.dtedit < @toDate AND
	o.idcustomer NOT IN (SELECT idcustomer FROM customer WHERE name2 LIKE '368')	


SELECT 'modelpic'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) modelpic FROM model m INNER JOIN modelpic mp ON m.idmodel = mp.idmodel WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'optimdocpos'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) optimdocpos FROM model m INNER JOIN optimdocpos odp ON m.idorderitem = odp.idorderitem WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'optimdocpos'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) optimdocpos FROM orders o INNER JOIN model m ON o.idorder = m.idorder INNER JOIN optimdocpos odp ON m.idorderitem = odp.idorderitem WHERE o.deleted IS NOT NULL END Execute(@str)

SELECT 'optimdoc'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) optimdoc FROM model m INNER JOIN optimdoc od ON m.idorder = od.idorder WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'modelcalc'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) modelcalc FROM model m INNER JOIN modelcalc mc ON m.idmodel = mc.idmodel WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'modelcalc'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) modelcalc FROM orders o INNER JOIN model m ON m.idorder = o.idorder INNER JOIN modelcalc mc ON m.idmodel = mc.idmodel WHERE o.deleted IS NOT NULL END Execute(@str)

SELECT 'modelcalc'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) modelcalc FROM modelcalc m WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'model'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) model FROM model WHERE deleted IS NOT NULL END Execute(@str)

SELECT 'equipmentprofileout'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) equipmentprofileout FROM manufactdoc m INNER JOIN equipmentprofileout epo ON m.idmanufactdoc = epo.idmanufactdoc WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'equipmentprofilein'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) equipmentprofilein FROM manufactdoc m INNER JOIN equipmentprofilein epi ON m.idmanufactdoc = epi.idmanufactdoc WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'equipmentdocfile'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) equipmentdocfile FROM manufactdoc m INNER JOIN equipmentdoc e ON m.idmanufactdoc = e.idmanufactdoc INNER JOIN equipmentdocfile edf ON e.idequipmentdoc = edf.idequipmentdoc WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'equipmentdoc'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) equipmentdoc FROM manufactdoc m INNER JOIN equipmentdoc ed ON m.idmanufactdoc = ed.idmanufactdoc WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'manufactdocpos'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) manufactdocpos FROM manufactdoc m INNER JOIN manufactdocpos mdp ON m.idmanufactdoc = mdp.idmanufactdoc WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'schedulemanufact'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) schedulemanufact FROM manufactdoc m INNER JOIN schedulemanufact sm ON m.idmanufactdoc = sm.idmanufact WHERE m.deleted IS NOT NULL END Execute(@str)

SELECT 'manufactdoc'; WHILE(@@ROWCOUNT > 0) BEGIN DELETE TOP(1000) manufactdoc FROM manufactdoc m WHERE m.deleted IS NOT NULL END Execute(@str)