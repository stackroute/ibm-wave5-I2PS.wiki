/load domain csv/

LOAD CSV WITH HEADERS FROM "file:///domain.csv" AS row MERGE (:domain{id: row.nodeid, name: row.name, parent_id: row.parentnodeid, type: row.nodetype,class:row.nodeclass,relation: row.parentrelation})

/load sub-domain csv/

LOAD CSV WITH HEADERS FROM "file:///subdomain.csv" AS row MERGE (:subdomain{id: row.nodeid, name: row.name, parent_id: row.parentnodeid, type: row.nodetype,class:row.nodeclass,relation: row.parentrelation})

/Relation between domain and sub-domain/

MATCH (parent:domain) MATCH (child:subdomain) WHERE parent.id = child.parent_id MERGE (child)-[:belongs_to]->(parent)