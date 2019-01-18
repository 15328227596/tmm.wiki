`<template>
    <div>
        <span :class="filtering" style="word-wrap: break-word;"  @dblclick.stop="dbclick"><slot></slot><i v-if="customize||list.length" @click.stop="flagTogger" v-popover:popover :class="popover_wcrw_visible?'el-icon-arrow-up':'el-icon-arrow-down'"></i></span>
        <el-popover
            ref="popover"
            placement="bottom"
            width="auto"
            trigger="click"
            class="_popover"
            v-model="popover_wcrw_visible">
            <span v-if="search">
                <el-input size="small" :placeholder="$t('Enter to search')" class="search" v-model="searchContent" @input="searchStart">
                    <i slot="suffix"
                    :class="['el-select__caret', 'el-input__icon', 'el-icon-search']"
                    @click="searchStart(searchContent)" 
                    ></i>
                </el-input>
                <hr>
            </span>
            <el-checkbox-group v-model="checkList" :class="'checkbox-'+setClass()" ref="checkBox">
                <template v-for="item in list">
                    <p v-if="simpleList"><el-checkbox :label="item" :ref="item"></el-checkbox></p>
                    <p v-else><el-checkbox :label="item.value" :ref="item.value">{{$t(item.text)}}</el-checkbox></p>
                </template>
            </el-checkbox-group>
            <hr>
            <span :class="filterClass" @click="filter">{{$t("Filter")}}</span>
            <span class="w-button" @click="reset">{{$t("Reset")}}</span>
        </el-popover>
    </div>
</template>`
`<script>
export default {
    name:"filterPopover",
    props:{
        list:Array,simpleList:{default:true},columnKey:String,customize:{default:false},clearFlag:Boolean,resetFlag:Boolean,
        filterList:Map,customizeList:String,search:{default:true}
        },
    data(){
        return{
            filterClass:"w-button disabled",
            checkList:[],
            popover_wcrw_visible:false,
            filtering:"",
            searchContent:""
        }
    },
    mounted(){
        this.customizeSetFilter();
    },
    methods:{
        searchStart(val){
            this.checkList=[];
            if(!val){
                return;
            }
            let reg=new RegExp(this.specialCharacters(val));
            this.list.forEach(element => {
                let str=this.simpleList?element:element.value;
                if(reg.test(str)){
                    this.checkList.push(str)
                }
            });
            if(this.checkList.length>0){
                var _ref=this.$refs[this.checkList[0]][0].$el;
                this.$refs.checkBox.$el.scrollTop=_ref.offsetTop-_ref.offsetHeight-50;
            }
            // this.filter();
        },
        specialCharacters(val){
            return val.replaceAll(/\(/,"\\\(").replaceAll(/\)/,'\\\)');
        },
        dbclick(){
            this.$emit("dbclick")
        },
        setClass(){
            let num=0;
            if(this.list==undefined){
                num=5;
            }else{
                num=this.list.length;
            }
            if(num<=5){
                return num;
            }else{
                return 5;
            }
        },
        flagTogger(){
            if(this.popover_wcrw_visible){
                this.popover_wcrw_visible=false;
            }else{
                this.popover_wcrw_visible=true;
            }
           
        },
        customizeSetFilter(){
            if(this.customize){
                this.list=this.filterList.get(this.customizeList)
            }
        },
        clear(){
            this.checkList=[];
            this.filtering="";
            this.searchContent="";
        }, 
        close(result){
            if(result) this.$emit("handlefilter",result,this.columnKey);
            this.popover_wcrw_visible=false;
        },
        filter(){
            if(this.checkList.length>0){
                this.flagTogger();
                this.filtering="back";
                this.close(this.checkList);
            }
        },
        reset(){
            this.checkList=[];
            this.filtering="";
            this.searchContent="";
            this.flagTogger();
            this.close(this.checkList);
        }
    },
    watch:{
        checkList(){
            if(this.checkList.length>0){
                this.filterClass="w-button";
            }else{
                this.filterClass="w-button disabled";
            }
        },
        resetFlag(){
            this.reset();
        },
        clearFlag(){
            this.clear();
        },
        popover_wcrw_visible(val){
            if(val&&this.checkList.length>0){
                this.$nextTick(_=>{
                    var _ref=this.$refs[this.checkList[0]][0].$el;
                    this.$refs.checkBox.$el.scrollTop=_ref.offsetTop-_ref.offsetHeight-50;
                })
            }
        }

    },
    updated(){
        this.customizeSetFilter();
    }
}
</script>`
`<style lang="less">

.loop(@start,@end)when(@end>@start){
    .loop(@start,@end - 1);
    .checkbox-@{end}{
        height: 20px*@end;
        overflow: auto;
    }
}
.loop(1,5);
.checkbox{
    height: 100px;
    overflow: auto;
}
.el-icon-search{
    cursor: pointer;
}
.el-icon-arrow-down,.el-icon-arrow-up{
    font-size: 12px;
    cursor: pointer;
}
.w-button{
    cursor: pointer;
    &:hover{
        color:royalblue;
    }
}
.w-checkbox{
    display: block;
}
.disabled{
    color: #A8A8A8;
    cursor: not-allowed;
    &:hover{
        color: #A8A8A8;
    }
}
.back{
    color: blue;
}
</style>

`