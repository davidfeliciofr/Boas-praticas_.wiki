let

    Source = Databricks.Query(

        host, 

        http,

        [

            Catalog=null, 

            Database=null, 

            EnableAutomaticProxyDiscovery=null

        ]

    )

in

    Source(query)
 