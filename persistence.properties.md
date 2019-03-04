It would be nice to be able to load a minimal `PersistenceUnitInfo` from a properties file.  Maybe like this:

    javax.persistence.units=test # whitespace insignificant, comma separated or something
    javax.persistence.unit.test.transactionType=JTA # default
    javax.persistence.unit.test.jtaDataSourceName=test # default is persistence unit name
    javax.persistence.unit.test.classes=com.foo.Bar, com.foo.Baz, com.foo.Quux


    