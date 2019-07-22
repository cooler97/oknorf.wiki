CREATE TABLE dbo.productionscheduler (
	idproductionscheduler INT NOT NULL PRIMARY KEY CLUSTERED,
	idpeoplecre INT REFERENCES people(idpeople),
	dtcre datetime,
	deleted datetime,
	name varchar(128),
	comment varchar(256),
);

CREATE TABLE dbo.productionschedulerpart (
	idproductionschedulerpart INT NOT NULL PRIMARY KEY CLUSTERED,
	idproductionscheduler INT REFERENCES productionscheduler(idproductionscheduler),
	name varchar(128),
	numpos int,
	deleted datetime,
	standart smallint,
	comment varchar(256)
);

CREATE TABLE dbo.productionscheduleritem (
	idproductionscheduleritem INT NOT NULL PRIMARY KEY CLUSTERED,
	idproductionschedulerpart INT REFERENCES productionschedulerpart(idproductionschedulerpart),
	idorder INT REFERENCES orders(idorder),
	idorderitem INT REFERENCES orderitem(idorderitem),
	deleted datetime,
	numpos int,
	comment varchar(256),
	comment2 varchar(256),
	comment3 varchar(256)
);