llvm::Type class

- enum   TypeID { 
   VoidTyID = 0, HalfTyID, FloatTyID, DoubleTyID, 
   X86_FP80TyID, FP128TyID, PPC_FP128TyID, LabelTyID, 
   MetadataTyID, X86_MMXTyID, TokenTyID, IntegerTyID, 
   FunctionTyID, StructTyID, ArrayTyID, PointerTyID, 
   VectorTyID 
 } 

Method:

- getTypeID()

- bool is{type}Ty() 
  <br> Type is type -> true  

llvm::Function class

Method:
- getFunctionType() 
  <br> Returns the FunctionType  return FunctionType*
- getReturnType() <br>Returns the type of the ret val. return Type*