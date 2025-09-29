<template>
  <view class="uni-container">
    <uni-forms ref="form" :model="formData" validateTrigger="bind">
      <uni-forms-item name="images" label="图片">
        <uni-data-checkbox :multiple="true" v-model="formData.images"></uni-data-checkbox>
      </uni-forms-item>
      <uni-forms-item name="header" label="标题" required>
        <uni-easyinput placeholder="帖子的标题" v-model="formData.header"></uni-easyinput>
      </uni-forms-item>
      <uni-forms-item name="content" label="正文" required>
        <uni-easyinput placeholder="帖子内容" v-model="formData.content"></uni-easyinput>
      </uni-forms-item>
      <uni-forms-item name="category_id" label="标签">
        <uni-data-checkbox :multiple="true" v-model="formData.category_id"></uni-data-checkbox>
      </uni-forms-item>
      <view class="uni-button-group">
        <button type="primary" class="uni-button" style="width: 100px;" @click="submit">提交</button>
        <navigator open-type="navigateBack" style="margin-left: 15px;">
          <button class="uni-button" style="width: 100px;">返回</button>
        </navigator>
      </view>
    </uni-forms>
  </view>
</template>

<script>
  import { validator } from '../../js_sdk/validator/posts.js';

  const db = uniCloud.database();
  const dbCmd = db.command;
  const dbCollectionName = 'posts';

  function getValidator(fields) {
    let result = {}
    for (let key in validator) {
      if (fields.includes(key)) {
        result[key] = validator[key]
      }
    }
    return result
  }

  

  export default {
    data() {
      let formData = {
        "images": [],
        "header": "",
        "content": "",
        "category_id": []
      }
      return {
        formData,
        formOptions: {},
        rules: {
          ...getValidator(Object.keys(formData))
        }
      }
    },
    onReady() {
      this.$refs.form.setRules(this.rules)
    },
    methods: {
      
      /**
       * 验证表单并提交
       */
      submit() {
        uni.showLoading({
          mask: true
        })
        this.$refs.form.validate().then((res) => {
          return this.submitForm(res)
        }).catch(() => {
        }).finally(() => {
          uni.hideLoading()
        })
      },

      /**
       * 提交表单
       */
      submitForm(value) {
        // 使用 clientDB 提交数据
        return db.collection(dbCollectionName).add(value).then((res) => {
          uni.showToast({
            title: '新增成功'
          })
          this.getOpenerEventChannel().emit('refreshData')
          setTimeout(() => uni.navigateBack(), 500)
        }).catch((err) => {
          uni.showModal({
            content: err.message || '请求服务失败',
            showCancel: false
          })
        })
      }
    }
  }
</script>
