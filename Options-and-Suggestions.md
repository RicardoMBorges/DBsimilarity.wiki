## Options to Help

## References
Published papers that used DBsimilarity:
* Lichendex - soon
* _Aristolochia trilabiata_ - soon

## Suggested uses
Users can apply DBsimilarity to several cases: 
* Chemical Space visualization

     * users can create a list of structures manually with (at least) some code, compounds name (optional), and SMILES structures

     * users can download available databases from established groups (e.g.: LotusNP, NPATlas, Knapsack, etc..)

* Similarity visualization of any list of structures with reference compounds to highlight promising compounds

     * users can filter structures with the desirable properties from well-established databases (e.g. ChEMBL, NPAtlas, etc..)

     * users can create a list of compounds from the literature to use as seeds within their similarity network

* Chemotaxonomy studies by color-coding and plotting the occurrence of compounds in different species

* Review biosynthesis pathways from co-occurring compounds in target specimens 

## Help
* Convert from SDF to CSV 

            from rdkit.Chem import PandasTools
            fn = [path...filename.sdf]
            df = PandasTools.LoadSDF(fn, embedProps=True, molColName=None, smilesName='smiles')
            df.to_csv('[filename].csv')`

* Rename columns

            df2 = df.rename(columns={'OldHeader1': 'NewHeaders1', ...
               'OldHeader2': 'NewHeaders2', ...
               'OldHeader3': 'NewHeaders3'})

* Filter only selected columns
     
            df2 = df[['Header1','Header2']]

* Remove selected columns

            df2 = df.loc[:,'Header']

* Save dataframe into CSV

            df.to_csv('filename.csv', sep=';', index=False)