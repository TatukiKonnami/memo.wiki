# LLVM Pass.h and surround fo Pass 
## Pass Introduction


## Function Pass

### about 
Function PassはFunction周りの解析・最適化を行うPass

### public member function
- FunctionPass (char &pid)
- Pass *  createPrinterPass (raw_ostream &OS, const std::string &Banner) const override <br>
  PrinterPassを作成
- virtual bool  runOnFunction (Function &F)=0<br>
  この中に解析・最適化に関する記述を書く 
- void  assignPassManager (PMStack &PMS, PassManagerType T) override <br>
  Pass Managerに登録
- PassManagerType  getPotentialPassManagerType () const override <br>
  Passの種類を返す
- llvm::pass public function member

## Function class
