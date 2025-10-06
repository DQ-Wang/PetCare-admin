<template>
  <view>
    <view class="uni-header">
      <view class="uni-group">
        <view class="uni-title"></view>
        <view class="uni-sub-title"></view>
      </view>
      <view class="uni-group">
        <input class="uni-search" type="text" v-model="query" @confirm="search" placeholder="请输入搜索内容" />
        <button class="uni-button" type="default" size="mini" @click="search">搜索</button>
        <button class="uni-button" type="default" size="mini" @click="navigateTo('./add')">新增</button>
        <button class="uni-button" type="default" size="mini" :disabled="!selectedIndexs.length" @click="delTable">批量删除</button>
        <download-excel class="hide-on-phone" :fields="exportExcel.fields" :data="exportExcelData" :type="exportExcel.type" :name="exportExcel.filename">
          <button class="uni-button" type="primary" size="mini">导出 Excel</button>
        </download-excel>
      </view>
    </view>
    <view class="uni-container">
      <unicloud-db ref="categoryUdb" collection="opendb-news-categories" field="_id,name" 
                   :getone="false" :page-size="1000" loadtime="manual" @load="onCategoryLoad">
      </unicloud-db>
      
      <unicloud-db ref="udb" :collection="collectionList" field="_id,post_id,header,user_id,like_count,category_id,create_date" :where="where" page-data="replace"
        :orderby="orderby" :getcount="true" :page-size="options.pageSize" :page-current="options.pageCurrent"
        v-slot:default="{data,pagination,loading,error,options}" :options="options" loadtime="manual" @load="onqueryload">
        <uni-table ref="table" :loading="loading" :emptyText="error.message || '没有更多数据'" border stripe type="selection" @selection-change="selectionChange">
          <uni-tr>
            <uni-th align="center" sortable @sort-change="sortChange($event, '_id')">帖子ID</uni-th>
            <uni-th align="center" filter-type="search" @filter-change="filterChange($event, 'header')" sortable @sort-change="sortChange($event, 'header')">标题</uni-th>
            <uni-th align="center" filter-type="search" @filter-change="filterChange($event, 'user_id')" sortable @sort-change="sortChange($event, 'user_id')">用户ID</uni-th>
            <uni-th align="center" sortable @sort-change="sortChange($event, 'like_count')">点赞量</uni-th>
            <uni-th align="center" sortable @sort-change="sortChange($event, 'category_id')">标签</uni-th>
            <uni-th align="center" sortable @sort-change="sortChange($event, 'create_date')">发布时间</uni-th>
            <uni-th align="center">操作</uni-th>
          </uni-tr>
          <uni-tr v-for="(item,index) in data" :key="index">
            <uni-td align="center">{{item._id}}</uni-td>
            <uni-td align="center">{{item.header}}</uni-td>
            <uni-td align="center">{{item.user_id}}</uni-td>
            <uni-td align="center">{{item.like_count || 0}}</uni-td>
            <uni-td align="center">{{getCategoryName(item.category_id)}}</uni-td>
            <uni-td align="center">{{formatDate(item.create_date)}}</uni-td>
            <uni-td align="center">
              <view class="uni-group">
                <button @click="navigateTo('./edit?id='+item._id, false)" class="uni-button" size="mini" type="primary">修改</button>
                <button @click="confirmDelete(item._id)" class="uni-button" size="mini" type="warn">删除</button>
              </view>
            </uni-td>
          </uni-tr>
        </uni-table>
        <view class="uni-pagination-box">
          <uni-pagination show-icon :page-size="pagination.size" v-model="pagination.current" :total="pagination.count" @change="onPageChanged" />
        </view>
      </unicloud-db>
    </view>
  </view>
</template>

<script>
  import { enumConverter, filterToWhere } from '../../js_sdk/validator/posts.js';

  const db = uniCloud.database()
  // 表查询配置
  const dbOrderBy = ''
  const dbSearchFields = [] 
  const pageSize = 20
  const pageCurrent = 1

  const orderByMapping = {
    "ascending": "asc",
    "descending": "desc"
  }

  export default {
    data() {
      return {
        collectionList: "posts",
        query: '',
        where: '',
        orderby: dbOrderBy,
        orderByFieldName: "",
        selectedIndexs: [],
        options: {
          pageSize,
          pageCurrent,
          filterData: {},
          ...enumConverter
        },
        imageStyles: {
          width: 64,
          height: 64
        },
        exportExcel: {
          "filename": "posts.xls",
          "type": "xls",
          "fields": {
            "帖子ID": "_id",
            "标题": "header",
            "用户ID": "user_id",
            "点赞量": "like_count",
            "标签": "category_id",
            "发布时间": "create_date"
          }
        },
        exportExcelData: [],
        categoryList: [],
        categoryMap: {}
      }
    },
    onLoad() {
      this._filter = {}
    },
    onReady() {
      // 先加载分类数据
      this.$refs.categoryUdb.loadData()
      // 再加载主数据
      this.$refs.udb.loadData()
    },
    methods: {
      onqueryload(data) {

        this.exportExcelData = data.map(item => {
          return {
            ...item,
            category_id: this.getCategoryName(item.category_id),
            create_date: this.formatDate(item.create_date)
          }
        })
      },
      onCategoryLoad(data) {
        this.categoryList = data
        // 创建分类ID到名称的映射
        this.categoryMap = {}
        data.forEach(category => {
          this.categoryMap[category._id] = category.name
        })
        console.log('分类数据已加载:', this.categoryList)
        console.log('分类映射已创建:', this.categoryMap)
      },
      getCategoryName(categoryId) {
        if (!categoryId) return '-'
        
        if (Array.isArray(categoryId)) {
          return categoryId.map(id => this.categoryMap[id] || id).join(', ')
        }
        
        return this.categoryMap[categoryId] || categoryId
      },
      // 格式化日期时间
      formatDate(timestamp) {
        if (!timestamp) return '-'
        
        const date = new Date(timestamp)
        
        const year = date.getFullYear()
        const month = String(date.getMonth() + 1).padStart(2, '0')
        const day = String(date.getDate()).padStart(2, '0')
        const hours = String(date.getHours()).padStart(2, '0')
        const minutes = String(date.getMinutes()).padStart(2, '0')
        const seconds = String(date.getSeconds()).padStart(2, '0')
        
        return `${year}-${month}-${day} ${hours}:${minutes}:${seconds}`
      },
      getWhere() {
        const query = this.query.trim()
        if (!query) {
          return ''
        }
        const queryRe = new RegExp(query, 'i')
        return dbSearchFields.map(name => queryRe + '.test(' + name + ')').join(' || ')
      },
      search() {
        const newWhere = this.getWhere()
        this.where = newWhere
        this.$nextTick(() => {
          this.loadData()
        })
      },
      loadData(clear = true) {
        this.$refs.udb.loadData({
          clear
        })
      },
      onPageChanged(e) {
        this.selectedIndexs.length = 0
        this.$refs.table.clearSelection()
        this.$refs.udb.loadData({
          current: e.current
        })
      },
      navigateTo(url, clear) {
        uni.navigateTo({
          url,
          events: {
            refreshData: () => {
              this.loadData(clear)
            }
          }
        })
      },
      selectedItems() {
        var dataList = this.$refs.udb.dataList
        return this.selectedIndexs.map(i => dataList[i]._id)
      },
      delTable() {
        this.$refs.udb.remove(this.selectedItems(), {
          success:(res) => {
            this.$refs.table.clearSelection()
          }
        })
      },
      selectionChange(e) {
        this.selectedIndexs = e.detail.index
      },
      confirmDelete(id) {
        this.$refs.udb.remove(id, {
          success:(res) => {
            this.$refs.table.clearSelection()
          }
        })
      },
      sortChange(e, name) {
        this.orderByFieldName = name;
        if (e.order) {
          this.orderby = name + ' ' + orderByMapping[e.order]
        } else {
          this.orderby = ''
        }
        this.$refs.table.clearSelection()
        this.$nextTick(() => {
          this.$refs.udb.loadData()
        })
      },
      filterChange(e, name) {
        this._filter[name] = {
          type: e.filterType,
          value: e.filter
        }
        let newWhere = filterToWhere(this._filter, db.command)
        if (Object.keys(newWhere).length) {
          this.where = newWhere
        } else {
          this.where = ''
        }
        this.$nextTick(() => {
          this.$refs.udb.loadData()
        })
      }
    }
  }
</script>

<style>
</style>