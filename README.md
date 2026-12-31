As a Powerbox engineer, I want every document update (TPI, torque spec, PDR/DDR and other release documents, uploaded or edited) to be validated against the actual NX/Teamcenter model before it is accepted, so that released documents never drift from the design.

Scope (investigation / spike):

Define what to compare between document and model: part numbers and revisions, BOM and quantities, NHA hierarchy, torque values per fastener, TPI steps against the components in the assembly
Identify the source of the "actual model" data: NX plugin, Teamcenter via SOA, or the replacement/snapshot data already persisted in blob storage
Identify how to extract values from uploaded PDF/Word documents: existing PR parser / AI parsing, or structured templates
Decide when validation runs (on upload, on edit, before release) and what happens on a mismatch (block, warn, or route for approval)
